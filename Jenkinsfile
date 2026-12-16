pipeline {
    agent {
        label 'fa23-bse-052-linux'
    }

    environment {
        RECEIVER_URL = 'http://host.docker.internal:5001'
        REPORT_TOKEN = 'fa23-bse-052-report-secret'
        JUNIT_XML    = 'junit-report.xml'
        JSON_REPORT  = 'test-report.json'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    echo "Job Name: ${JOB_NAME}"
                    echo "Build Number: ${BUILD_NUMBER}"
                    echo "Agent Name: ${NODE_NAME}"
                    pwd
                    python3 --version
                    git --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    if [ -f requirements.txt ]; then
                        python3 -m pip install --break-system-packages -r requirements.txt
                    fi
                '''
            }
        }

        stage('Test') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    python3 -m pytest -v --junitxml="${JUNIT_XML}"
                '''
            }
        }

        stage('Generate Report') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    export GITHUB_REPOSITORY="${GITHUB_REPOSITORY:-Shayankhan28/Devops-lab-midterm}"
                    export GITHUB_REF_NAME="${GITHUB_REF_NAME:-${GIT_BRANCH:-main}}"
                    export GITHUB_SHA="${GITHUB_SHA:-${GIT_COMMIT:-unknown}}"
                    export GITHUB_RUN_ID="${BUILD_NUMBER}"
                    python3 - << 'EOF'
import json, os, sys
from pathlib import Path
sys.path.insert(0, os.getcwd())
from scripts.generate_report import build_report

xml_path = Path(os.environ["JUNIT_XML"])
if not xml_path.exists():
    raise FileNotFoundError(f"{xml_path} not found")

report = build_report(xml_path)
Path(os.environ["JSON_REPORT"]).write_text(json.dumps(report, indent=2), encoding="utf-8")
print(f"Generated {os.environ['JSON_REPORT']}: {report['overall_status']} ({report['passed_tests']} passed, {report['failed_tests']} failed)")
EOF
                '''
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: "${JUNIT_XML}, ${JSON_REPORT}", allowEmptyArchive: true
            }
        }

        stage('Send Report') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    if [ -f "${JSON_REPORT}" ]; then
                        curl -fsS -X POST "${RECEIVER_URL}/report" \
                          -H "Content-Type: application/json" \
                          -H "Authorization: Bearer ${REPORT_TOKEN}" \
                          --data-binary @"${JSON_REPORT}"
                        echo ""
                    fi
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: "${JUNIT_XML}, ${JSON_REPORT}", allowEmptyArchive: true
            sh '''
                if [ -f "${JSON_REPORT}" ]; then
                    curl -fsS -X POST "${RECEIVER_URL}/report" \
                      -H "Content-Type: application/json" \
                      -H "Authorization: Bearer ${REPORT_TOKEN}" \
                      --data-binary @"${JSON_REPORT}" || true
                    echo ""
                fi
            '''
        }
        success {
            echo "Pipeline succeeded on agent ${NODE_NAME} (Build #${BUILD_NUMBER})."
        }
        failure {
            echo "Pipeline failed on agent ${NODE_NAME} (Build #${BUILD_NUMBER}). Report archived and sent."
        }
    }
}