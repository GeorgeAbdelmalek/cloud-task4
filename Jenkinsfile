pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            python3 -m venv venv
                            venv/bin/pip install -r requirements.txt
                            venv/bin/python -m py_compile calculator.py
                        '''
                    } else {
                        bat '''
                            python -m venv venv
                            if errorlevel 1 exit /b 1
                            venv\\Scripts\\pip install -r requirements.txt
                            if errorlevel 1 exit /b 1
                            venv\\Scripts\\python -m py_compile calculator.py
                        '''
                    }
                }
            }
        }

        stage('Run Unit Tests') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'venv/bin/python -m pytest -v --junitxml=results.xml'
                    } else {
                        bat 'venv\\Scripts\\python -m pytest -v --junitxml=results.xml'
                    }
                }
            }
        }
    }

    post {
        always {
            junit 'results.xml'
        }
    }
}
