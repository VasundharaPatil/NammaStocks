
pipeline {
    agent {
        label 'built-in'
    }

    options {
        timestamps()
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    environment {
        GITLEAKS_IMAGE = 'ghcr.io/gitleaks/gitleaks:v8.30.1'
        MAVEN_IMAGE = 'maven:3.9-eclipse-temurin-17'
        MYSQL_IMAGE = 'mysql:8.0'

        DOCKER_IMAGE = 'nammastocks'
        DOCKER_TAG = 'ci'

        TEST_NETWORK = "nammastocks-test-${BUILD_NUMBER}"
        MYSQL_CONTAINER = "nammastocks-mysql-${BUILD_NUMBER}"
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out NammaStocks repository...'

                git branch: 'main',
                    url: 'https://github.com/VasundharaPatil/NammaStocks.git'
            }
        }

        stage('Gitleaks Secret Scan') {
            steps {
                echo 'Scanning repository for exposed secrets...'

                sh '''
                    docker run --rm \
                        -v "$WORKSPACE:/repo" \
                        -w /repo \
                        "$GITLEAKS_IMAGE" \
                        git . \
                        --redact=100 \
                        --report-format=json \
                        --report-path=/repo/gitleaks-report.json \
                        --exit-code=0
                '''
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building NammaStocks application using Maven Docker...'

                sh '''
                    docker run --rm \
                        --user "$(id -u):$(id -g)" \
                        -v "$WORKSPACE:/workspace" \
                        -w /workspace \
                        "$MAVEN_IMAGE" \
                        mvn -Dmaven.repo.local=/tmp/m2 \
                        clean package -DskipTests
                '''
            }
        }

        stage('Start MySQL Test Service') {
            steps {
                echo 'Starting temporary MySQL test database...'

                sh '''
                    set -eu
                    set +x

                    APP_PROPS="$WORKSPACE/src/main/resources/application.properties"

                    DB_PASSWORD="$(sed -n 's/^spring.datasource.password=//p' "$APP_PROPS" | head -n 1)"

                    if [ -z "$DB_PASSWORD" ]; then
                        echo "Database password is empty. Cannot start MySQL."
                        exit 1
                    fi

                    docker network create "$TEST_NETWORK"

                    export MYSQL_ROOT_PASSWORD="$DB_PASSWORD"

                    docker run -d --rm \
                        --name "$MYSQL_CONTAINER" \
                        --network "$TEST_NETWORK" \
                        --network-alias mysql-service \
                        -e MYSQL_ROOT_PASSWORD \
                        -e MYSQL_DATABASE=stock_market \
                        "$MYSQL_IMAGE"

                    unset DB_PASSWORD
                    unset MYSQL_ROOT_PASSWORD

                    echo "Waiting for MySQL to become ready..."

                    READY=0

                    for i in $(seq 1 60); do
                        if docker exec "$MYSQL_CONTAINER" \
                            mysqladmin ping -uroot --silent \
                            >/dev/null 2>&1; then
                            READY=1
                            break
                        fi

                        sleep 2
                    done

                    if [ "$READY" -ne 1 ]; then
                        echo "MySQL did not become ready."
                        docker logs "$MYSQL_CONTAINER"
                        exit 1
                    fi

                    echo "MySQL is ready."
                '''
            }
        }

        stage('Maven Tests') {
            steps {
                echo 'Running Maven tests with MySQL connectivity...'

                sh '''
                    docker run --rm \
                        --user "$(id -u):$(id -g)" \
                        --network "$TEST_NETWORK" \
                        -v "$WORKSPACE:/workspace" \
                        -w /workspace \
                        "$MAVEN_IMAGE" \
                        mvn -Dmaven.repo.local=/tmp/m2 test
                '''
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building NammaStocks Docker image...'

                sh '''
                    docker build \
                        -t "$DOCKER_IMAGE:$DOCKER_TAG" \
                        .
                '''
            }
        }
    }

    post {
        always {
            echo 'Archiving CI reports...'

            archiveArtifacts(
                artifacts: 'gitleaks-report.json,target/surefire-reports/**/*',
                allowEmptyArchive: true
            )

            junit(
                testResults: 'target/surefire-reports/*.xml',
                allowEmptyResults: true
            )

            echo 'Cleaning temporary MySQL test environment...'

            sh '''
                docker rm -f "$MYSQL_CONTAINER" >/dev/null 2>&1 || true

                docker network rm "$TEST_NETWORK" >/dev/null 2>&1 || true
            '''
        }

        success {
            echo 'NammaStocks CI pipeline completed successfully.'
        }

        failure {
            echo 'NammaStocks CI pipeline failed. Check the failed stage and reports.'
        }
    }
}
