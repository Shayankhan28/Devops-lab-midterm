pipeline {
    agent any

    environment {
        RECEIVER_URL = 'http://127.0.0.1:5001'
        REPORT_TOKEN = 'fa23-bse-052-report-secret'
        JUNIT_XML    = 'junit-report.xml'
        JSON_REPORT  = 'test-report.json'
        PYTHON_EXE   = 'D:\\7th Semester\\Devops\\Lab\\Lab Mid\\Lab-mid-term\\venv\\Scripts\\python.exe'
        DOCKER_EXE   = 'C:\\Users\\mshay\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        DOCKER_IMAGE = 'mshayankhan/assignment-portal'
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
                    "%DOCKER_EXE%" version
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

        stage('Build & Push Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat '''
                        set SHORT_SHA=%GIT_COMMIT:~0,7%
                        echo %DOCKER_PASS%| "%DOCKER_EXE%" login -u "%DOCKER_USER%" --password-stdin || exit /b 1
                        "%DOCKER_EXE%" build -t %DOCKER_IMAGE%:%SHORT_SHA% -t %DOCKER_IMAGE%:latest . || exit /b 1
                        "%DOCKER_EXE%" push %DOCKER_IMAGE%:%SHORT_SHA% || exit /b 1
                        "%DOCKER_EXE%" push %DOCKER_IMAGE%:latest || exit /b 1
                        "%DOCKER_EXE%" logout
                    '''
                }
            }
        }

        stage('Deploy & Health Check') {
            steps {
                // \\" reaches cmd as \" so Docker receives the health command as one argument
                bat '''
                    "%DOCKER_EXE%" rm -f assignment-portal >nul 2>&1
                    "%DOCKER_EXE%" run -d --name assignment-portal -p 8000:8000 -e DATA_DIR=/data -v portal-data:/data --health-cmd="python -c \\"import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/')\\"" --health-interval=10s --health-timeout=5s --health-retries=5 --health-start-period=10s %DOCKER_IMAGE%:latest || exit /b 1
                    powershell -NoProfile -Command "$ok=$false; for ($i=1; $i -le 12; $i++) { try { $r = Invoke-WebRequest -Uri 'http://127.0.0.1:8000/' -UseBasicParsing -TimeoutSec 3; Write-Host 'Healthy HTTP' $r.StatusCode; $ok=$true; break } catch { Write-Host 'Waiting...' $i; Start-Sleep -Seconds 5 } }; if (-not $ok) { exit 1 }"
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