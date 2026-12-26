pipeline {
    agent any

    environment {
        DOCKER_EXE      = 'C:\\Users\\Mahad\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        COMPOSE_EXE     = 'C:\\Users\\Mahad\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker-compose.exe'
        IMAGE_REPO      = 'mahadf401/devops-assignment-portal'
        COMPOSE_PROJECT = 'devops-assignment-portal'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                script {
                    env.SHORT_SHA = env.GIT_COMMIT ? env.GIT_COMMIT.take(7) : 'local'
                    env.IMAGE_TAG = "${env.IMAGE_REPO}:${env.SHORT_SHA}"
                }
                echo "Building image: ${env.IMAGE_TAG}"
            }
        }

        stage('Build Docker Image') {
            steps {
                bat """
                    "%DOCKER_EXE%" build -t "%IMAGE_TAG%" -t "%IMAGE_REPO%:latest" .
                """
            }
        }

        stage('Run Automated Tests') {
            steps {
                bat """
                    "%DOCKER_EXE%" rm -f portal-ci-tests-%BUILD_NUMBER% >nul 2>&1
                    "%DOCKER_EXE%" run --name portal-ci-tests-%BUILD_NUMBER% -e DATA_DIR=/tmp/test_data "%IMAGE_TAG%" pytest -v --junitxml=/tmp/test-results.xml
                    set "TEST_EXIT=%ERRORLEVEL%"
                    "%DOCKER_EXE%" cp portal-ci-tests-%BUILD_NUMBER%:/tmp/test-results.xml test-results.xml >nul 2>&1
                    "%DOCKER_EXE%" rm -f portal-ci-tests-%BUILD_NUMBER% >nul 2>&1
                    exit /b %TEST_EXIT%
                """
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    bat '''
                        set "DOCKER_CONFIG=%WORKSPACE%\\.docker_cfg"
                        powershell -NoProfile -Command "New-Item -ItemType Directory -Force '%DOCKER_CONFIG%' | Out-Null; Set-Content -Path '%DOCKER_CONFIG%\\config.json' -Value '{}' -Encoding Ascii"
                        @echo %DH_PASS%|"%DOCKER_EXE%" login -u "%DH_USER%" --password-stdin
                        if errorlevel 1 exit /b 1
                        "%DOCKER_EXE%" push "%IMAGE_TAG%"
                        if errorlevel 1 exit /b 1
                        "%DOCKER_EXE%" push "%IMAGE_REPO%:latest"
                        if errorlevel 1 exit /b 1
                        "%DOCKER_EXE%" logout
                    '''
                }
            }
        }

        stage('Deploy with Compose') {
            steps {
                bat """
                    set "PORTAL_IMAGE=%IMAGE_TAG%"
                    "%COMPOSE_EXE%" -p "%COMPOSE_PROJECT%" up -d --no-build portal
                """
            }
        }

        stage('Health Check') {
            steps {
                bat '''
                    powershell -NoProfile -Command "$ok=$false; for($i=1; $i -le 12; $i++){ try { $r=Invoke-WebRequest -UseBasicParsing -Uri 'http://127.0.0.1:5000/health' -TimeoutSec 5; if($r.StatusCode -eq 200){ Write-Host ('HEALTH CHECK PASSED: ' + $r.Content); $ok=$true; break } } catch { Write-Host ('Attempt ' + $i + ' waiting for portal...') }; Start-Sleep -Seconds 3 }; if(-not $ok){ exit 1 }"
                    if errorlevel 1 exit /b 1
                    "%COMPOSE_EXE%" -p "%COMPOSE_PROJECT%" ps
                '''
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'test-results.xml'
            bat '''
                if exist "%WORKSPACE%\\.docker_cfg" rmdir /s /q "%WORKSPACE%\\.docker_cfg"
            '''
        }
        success {
            echo "Pipeline PASSED! Deployed ${env.IMAGE_TAG} to http://localhost:5000"
        }
        failure {
            echo "Pipeline FAILED! Deployment did not proceed (or failed health check)."
        }
    }
}