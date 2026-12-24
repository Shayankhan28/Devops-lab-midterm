pipeline {
    agent any

    environment {
        RECEIVER_URL = 'http://127.0.0.1:5001'
        REPORT_TOKEN = 'fa23-bse-052-report-secret'
        JUNIT_XML    = 'junit-report.xml'
        JSON_REPORT  = 'test-report.json'
        PYTHON_EXE   = 'D:\\7th Semester\\Devops\\Lab\\Lab Mid\\Lab-mid-term\\venv\\Scripts\\python.exe'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment Check') {
            steps {
                bat '''
                    echo Job Name: %JOB_NAME%
                    echo Build Number: %BUILD_NUMBER%
                    echo Agent Name: %NODE_NAME%
                    cd
                    "%PYTHON_EXE%" --version
                    git --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '''
                    if exist requirements.txt (
                        "%PYTHON_EXE%" -m pip install -r requirements.txt
                    )
                '''
            }
        }

        stage('Test') {
            steps {
                bat '''
                    "%PYTHON_EXE%" -m pytest -v --junitxml="%JUNIT_XML%"
                '''
            }
        }

        stage('Generate Report') {
            steps {
                bat '''
                    set GITHUB_REPOSITORY=Shayankhan28/Devops-lab-midterm
                    set GITHUB_REF_NAME=main
                    set GITHUB_SHA=%GIT_COMMIT%
                    set GITHUB_RUN_ID=%BUILD_NUMBER%
                    "%PYTHON_EXE%" -c "import json, os, sys; from pathlib import Path; sys.path.insert(0, os.getcwd()); from scripts.generate_report import build_report; xml_path = Path(os.environ['JUNIT_XML']); assert xml_path.exists(); r = build_report(xml_path); Path(os.environ['JSON_REPORT']).write_text(json.dumps(r, indent=2), encoding='utf-8'); print('Generated', os.environ['JSON_REPORT'], r['overall_status'], r['passed_tests'], 'passed,', r['failed_tests'], 'failed')"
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
                bat '''
                    if exist "%JSON_REPORT%" (
                        curl.exe -fsS -X POST "%RECEIVER_URL%/report" -H "Content-Type: application/json" -H "Authorization: Bearer %REPORT_TOKEN%" --data-binary @"%JSON_REPORT%" || (echo Receiver not running, skipping upload. & exit /b 0)
                    )
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: "${JUNIT_XML}, ${JSON_REPORT}", allowEmptyArchive: true
            bat '''
                if exist "%JSON_REPORT%" (
                    curl.exe -fsS -X POST "%RECEIVER_URL%/report" -H "Content-Type: application/json" -H "Authorization: Bearer %REPORT_TOKEN%" --data-binary @"%JSON_REPORT%" || exit /b 0
                )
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