
pipeline {
    agent any

    environment {
        JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
        PATH = "${JAVA_HOME}/bin:${PATH}"
        IMAGE = "nammastocks:${BUILD_NUMBER}"
        DB_PASSWORD = 'nammapass123'
    }

    stages {

        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/VasundharaPatil/NammaStocks.git'
            }
        }

        stage('Gitleaks - Secret Scan') {
            steps {
                sh '''
                    docker run --rm \
                      --user $(id -u):$(id -g) \
                      -v "$PWD":/repo \
                      zricethezav/gitleaks:latest detect \
                      --source /repo \
                      --report-format json \
                      --report-path /repo/gitleaks-report.json \
                      --exit-code 0
                '''
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    chmod +x mvnw
                    ./mvnw -B clean package -DskipTests
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        ./mvnw -B \
                          org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                          -Dsonar.projectKey=nammastocks \
                          -Dsonar.projectName=NammaStocks \
                          -Dsonar.host.url=$SONAR_HOST_URL \
                          -Dsonar.login=$SONAR_AUTH_TOKEN
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                catchError(
                    buildResult: 'SUCCESS',
                    stageResult: 'UNSTABLE'
                ) {
                    timeout(time: 5, unit: 'MINUTES') {
                        script {
                            def qg = waitForQualityGate(
                                abortPipeline: false,
                                webhookSecretId: 'sonarqube-webhook-secret'
                            )

                            echo "Quality Gate Status: ${qg.status}"
                        }
                    }
                }
            }
        }

        // Generate SonarQube JSON Report
        stage('SonarQube JSON Report') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        python3 - <<'PY'
import os
import json
import base64
import urllib.request
import urllib.parse

host = os.environ["SONAR_HOST_URL"].rstrip("/")
token = os.environ.get("SONAR_AUTH_TOKEN")

if not token:
    raise SystemExit("SonarQube token is not available")

project = "nammastocks"

def get_api(endpoint, params):
    url = host + endpoint + "?" + urllib.parse.urlencode(params)

    auth = base64.b64encode(
        (token + ":").encode()
    ).decode()

    req = urllib.request.Request(
        url,
        headers={"Authorization": "Basic " + auth}
    )

    with urllib.request.urlopen(req, timeout=30) as response:
        return json.loads(response.read().decode())

metrics = get_api(
    "/api/measures/component",
    {
        "component": project,
        "metricKeys": "bugs,vulnerabilities,code_smells,coverage,duplicated_lines_density,ncloc"
    }
)

quality_gate = get_api(
    "/api/qualitygates/project_status",
    {"projectKey": project}
)

issues = get_api(
    "/api/issues/search",
    {
        "componentKeys": project,
        "ps": "100",
        "resolved": "false"
    }
)

report = {
    "project": project,
    "quality_gate": quality_gate.get("projectStatus", {}),
    "metrics": metrics.get("component", {}).get("measures", []),
    "issues": issues.get("issues", []),
    "total_issues_returned": len(issues.get("issues", []))
}

with open("sonarqube-report.json", "w") as file:
    json.dump(report, file, indent=4)

print("SonarQube JSON report generated successfully.")
PY
                    '''
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    cp target/*.jar nammastocks.jar
                    docker build -t $IMAGE .
                '''
            }
        }

        stage('Trivy - Image Scan') {
            steps {
                sh '''
                    docker run --rm \
                      -v /var/run/docker.sock:/var/run/docker.sock \
                      -v trivy-cache:/root/.cache \
                      aquasec/trivy:latest \
                      --quiet image \
                      --scanners vuln \
                      --severity HIGH,CRITICAL \
                      --exit-code 0 \
                      --format json \
                      $IMAGE > trivy-image-report.json
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker network inspect namma-net >/dev/null 2>&1 || docker network create namma-net

                    if ! docker inspect namma-mysql >/dev/null 2>&1; then
                      docker run -d --name namma-mysql --network namma-net \
                        -e MYSQL_ROOT_PASSWORD=$DB_PASSWORD \
                        -e MYSQL_DATABASE=stock_market \
                        -v namma_mysql_data:/var/lib/mysql \
                        mysql:8.0
                    else
                      docker start namma-mysql || true
                    fi

                    for i in $(seq 1 30); do
                      docker exec namma-mysql mysqladmin ping -uroot -p$DB_PASSWORD --silent && break
                      sleep 3
                    done

                    docker rm -f namma-app || true
                    docker run -d --name namma-app --network namma-net -p 8085:8080 \
                      -e SPRING_DATASOURCE_URL=jdbc:mysql://namma-mysql:3306/stock_market \
                      -e SPRING_DATASOURCE_USERNAME=root \
                      -e SPRING_DATASOURCE_PASSWORD=$DB_PASSWORD \
                      $IMAGE
                '''
            }
        }

        stage('Verify App') {
            steps {
                sh '''
                    for i in $(seq 1 20); do
                      curl -sf -o /dev/null http://localhost:8085 && echo "App is up" && exit 0
                      sleep 3
                    done

                    echo "App did not respond"
                    docker logs namma-app | tail -30
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*-report.json',
                             allowEmptyArchive: true
        }

        success {
            echo "Pipeline completed. Image: ${IMAGE}. App: http://localhost:8085"
        }

        failure {
            echo "Pipeline failed. Check the console output."
        }
    }
}
