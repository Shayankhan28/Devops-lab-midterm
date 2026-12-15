pipeline {
    agent {
        label 'fa23-bse-052-linux'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Environment & Dependencies') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    pwd
                    ls -la
                    python3 --version
                    git --version
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    export PATH="$HOME/.local/bin:$PATH"
                    if [ -f requirements.txt ]; then
                        python3 -m pip install --break-system-packages -r requirements.txt
                    fi
                    if ls test_*.py *_test.py 1>/dev/null 2>&1 || [ -d tests ]; then
                        python3 -m pytest -v
                    else
                        echo "No test files found yet - pipeline stage verified."
                    fi
                '''
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded on agent fa23-bse-052-linux!"
        }
        failure {
            echo "Pipeline failed. Check console output."
        }
    }
}