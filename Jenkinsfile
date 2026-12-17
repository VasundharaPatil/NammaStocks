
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

        SONAR_PROJECT_KEY = 'nammastocks'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Checking out NammaStocks repository...'

                git branch: 'main',
                    url: 'https://github.com/VasundharaPatil/NammaStocks.git'

                sh '''
                    mkdir -p reports/gitleaks
                    mkdir -p reports/sonar
                    mkdir -p reports/trivy
                    mkdir -p reports/html
                '''
            }
        }

        // 1. GITLEAKS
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
                        --report-path=/repo/reports/gitleaks/gitleaks-report.json \
                        --exit-code=0
                '''
            }
        }

        // 2. MAVEN BUILD
        stage('Maven Build') {
            steps {
                echo 'Building NammaStocks application...'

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

        // 3. START MYSQL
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

                    echo "Waiting for MySQL..."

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

        // 4. MAVEN TESTS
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

        // 5. SONARQUBE ANALYSIS
        stage('SonarQube Analysis') {
            steps {
                echo 'Running SonarQube code analysis...'

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        set -eu

                        docker run --rm \
                            --user "$(id -u):$(id -g)" \
                            -v "$WORKSPACE:/workspace" \
                            -w /workspace \
                            -e SONAR_HOST_URL \
                            -e SONAR_AUTH_TOKEN \
                            "$MAVEN_IMAGE" \
                            mvn -Dmaven.repo.local=/tmp/m2 \
                            org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                            -Dsonar.projectKey="$SONAR_PROJECT_KEY" \
                            -Dsonar.projectName=NammaStocks \
                            -Dsonar.host.url="$SONAR_HOST_URL" \
                            -Dsonar.token="$SONAR_AUTH_TOKEN"
                    '''
                }
            }
        }

        // 6. QUALITY GATE
        stage('SonarQube Quality Gate') {
            steps {
                catchError(
                    buildResult: 'SUCCESS',
                    stageResult: 'UNSTABLE'
                ) {
                    timeout(time: 5, unit: 'MINUTES') {
                        script {
                            def qg = waitForQualityGate(
                                abortPipeline: false
                            )

                            echo "SonarQube Quality Gate: ${qg.status}"
                        }
                    }
                }
            }
        }

        // 7. SONARQUBE JSON REPORT
        stage('SonarQube JSON Report') {
            steps {
                echo 'Generating SonarQube JSON report...'

                withSonarQubeEnv('SonarQube') {
                    sh '''
                        python3 - <<'PY'
import os
import json
import base64
import urllib.request
import urllib.parse

host = os.environ["SONAR_HOST_URL"].rstrip("/")
token = os.environ.get("SONAR_AUTH_TOKEN")
project = os.environ["SONAR_PROJECT_KEY"]

if not token:
    raise SystemExit("SonarQube authentication token is unavailable.")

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
    "total_issues": issues.get("total", 0),
    "total_issues_returned": len(issues.get("issues", []))
}

with open("reports/sonar/sonarqube-report.json", "w") as f:
    json.dump(report, f, indent=4)

print("SonarQube JSON report generated.")
PY
                    '''
                }
            }
        }

        // 8. DOCKER IMAGE BUILD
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

        // 9. TRIVY IMAGE SCAN
        stage('Trivy Image Scan') {
            steps {
                echo 'Scanning Docker image with Trivy...'

                sh '''
                    trivy image \
                        --scanners vuln \
                        --severity HIGH,CRITICAL \
                        --exit-code 0 \
                        --format json \
                        --output reports/trivy/trivy-image-report.json \
                        "$DOCKER_IMAGE:$DOCKER_TAG"
                '''
            }
        }

        // 10. HTML REPORTS AND CONSOLIDATED SUMMARY
        stage('Generate HTML Reports and Security Summary') {
            steps {
                echo 'Generating HTML reports and consolidated security summary...'

                sh '''
                    python3 - <<'PY'
import json
import html
import os

BASE = "reports"

def load_json(path, default):
    try:
        with open(path) as f:
            return json.load(f)
    except (FileNotFoundError, json.JSONDecodeError):
        return default

def write_html(path, title, subtitle, headers, rows):
    header_html = "".join(
        "<th>" + html.escape(str(h)) + "</th>"
        for h in headers
    )

    body_html = ""

    for row in rows:
        cells = "".join(
            "<td>" + html.escape(str(value)) + "</td>"
            for value in row
        )
        body_html += "<tr>" + cells + "</tr>"

    if not rows:
        body_html = (
            '<tr><td colspan="' + str(len(headers)) +
            '">No findings returned.</td></tr>'
        )

    document = """<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>""" + html.escape(title) + """</title>
<style>
body {
    font-family: Arial, sans-serif;
    margin: 35px;
    background: #f5f6fa;
}
h1 { color: #24324a; }
p { color: #555; }
table {
    border-collapse: collapse;
    width: 100%;
    background: white;
}
th, td {
    border: 1px solid #ddd;
    padding: 10px;
    text-align: left;
}
th {
    background: #24324a;
    color: white;
}
tr:nth-child(even) { background: #f2f2f2; }
</style>
</head>
<body>
<h1>""" + html.escape(title) + """</h1>
<p>""" + html.escape(subtitle) + """</p>
<table>
<thead><tr>""" + header_html + """</tr></thead>
<tbody>""" + body_html + """</tbody>
</table>
</body>
</html>
"""

    with open(path, "w") as f:
        f.write(document)

# GITLEAKS
gitleaks = load_json(
    BASE + "/gitleaks/gitleaks-report.json", []
)

gitleaks_rows = []

if isinstance(gitleaks, list):
    for finding in gitleaks:
        gitleaks_rows.append([
            finding.get("RuleID", ""),
            finding.get("File", ""),
            finding.get("StartLine", ""),
            "[REDACTED]" if finding.get("Secret") else ""
        ])

gitleaks_count = len(gitleaks_rows)

write_html(
    BASE + "/html/gitleaks-report.html",
    "Gitleaks Security Report",
    "Total secret findings: " + str(gitleaks_count),
    ["Rule", "File", "Line", "Secret"],
    gitleaks_rows
)

# TRIVY
trivy = load_json(
    BASE + "/trivy/trivy-image-report.json", {}
)

trivy_rows = []

severity_counts = {
    "CRITICAL": 0,
    "HIGH": 0,
    "MEDIUM": 0,
    "LOW": 0,
    "UNKNOWN": 0
}

for result in trivy.get("Results", []):
    for vuln in result.get("Vulnerabilities") or []:
        severity = vuln.get("Severity", "UNKNOWN").upper()

        if severity not in severity_counts:
            severity = "UNKNOWN"

        severity_counts[severity] += 1

        trivy_rows.append([
            result.get("Target", ""),
            vuln.get("VulnerabilityID", ""),
            vuln.get("PkgName", ""),
            severity,
            vuln.get("InstalledVersion", ""),
            vuln.get("FixedVersion", "")
        ])

trivy_count = len(trivy_rows)

write_html(
    BASE + "/html/trivy-report.html",
    "Trivy Vulnerability Report",
    "Total vulnerabilities: " + str(trivy_count),
    ["Target", "Vulnerability ID", "Package",
     "Severity", "Installed Version", "Fixed Version"],
    trivy_rows
)

# SONARQUBE
sonar = load_json(
    BASE + "/sonar/sonarqube-report.json", {}
)

sonar_rows = []

for issue in sonar.get("issues", []):
    sonar_rows.append([
        issue.get("severity", ""),
        issue.get("type", ""),
        issue.get("component", "").split(":")[-1],
        issue.get("message", "")
    ])

metrics = {}

for measure in sonar.get("metrics", []):
    metrics[measure.get("metric", "")] = measure.get("value", "")

quality_gate = sonar.get("quality_gate", {})
quality_status = quality_gate.get("status", "UNKNOWN")

write_html(
    BASE + "/html/sonarqube-report.html",
    "SonarQube Code Quality Report",
    "Quality Gate: " + str(quality_status),
    ["Severity", "Type", "File", "Message"],
    sonar_rows
)

# CONSOLIDATED SUMMARY
summary = {
    "project": "NammaStocks",
    "build_number": os.environ.get("BUILD_NUMBER", ""),
    "gitleaks": {
        "total_secret_findings": gitleaks_count
    },
    "trivy": {
        "total_vulnerabilities": trivy_count,
        "severity_counts": severity_counts
    },
    "sonarqube": {
        "quality_gate": quality_status,
        "bugs": metrics.get("bugs", "N/A"),
        "vulnerabilities": metrics.get("vulnerabilities", "N/A"),
        "code_smells": metrics.get("code_smells", "N/A"),
        "coverage": metrics.get("coverage", "N/A"),
        "total_issues": sonar.get("total_issues", 0)
    }
}

with open(BASE + "/security-summary.json", "w") as f:
    json.dump(summary, f, indent=4)

print("Gitleaks HTML report generated.")
print("Trivy HTML report generated.")
print("SonarQube HTML report generated.")
print("Security summary generated.")
PY
                '''
            }
        }
    }

    post {
        always {
            echo 'Archiving CI and security reports...'

            archiveArtifacts(
                artifacts: 'reports/**/*,target/surefire-reports/**/*',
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
            echo 'Security reports are available in build artifacts.'
        }

        failure {
            echo 'NammaStocks CI pipeline failed. Check the failed stage and reports.'
        }
    }
}
