
pipeline {
    agent any

    environment {
        DOCKER_USER = 'ayana04'
        IMAGE_NAME = 'jenkins-k8s-demo'
        KUBECONFIG = 'C:\\ProgramData\\Jenkins\\kube\\config'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image...'

                bat '''
                    docker build -t %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER% .
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing Docker Image to Docker Hub...'

                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        powershell -NoProfile -NonInteractive -Command "$env:DOCKER_TOKEN | docker login -u $env:DOCKER_USERNAME --password-stdin"

                        if errorlevel 1 exit /b 1

                        docker push %DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Checking Kubernetes Connection...'

                bat '''
                    kubectl get nodes

                    if errorlevel 1 exit /b 1

                    echo Updating Kubernetes Deployment...

                    kubectl set image deployment/jenkins-demo nginx=%DOCKER_USER%/%IMAGE_NAME%:%BUILD_NUMBER%

                    if errorlevel 1 exit /b 1

                    echo Checking Deployment Rollout...

                    kubectl rollout status deployment/jenkins-demo --timeout=180s

                    if errorlevel 1 exit /b 1
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline Completed.'

            bat 'docker logout >nul 2>&1 || exit /b 0'
        }

        success {
            echo 'SUCCESS: Docker image built, pushed and deployed!'
        }

        failure {
            echo 'FAILED: Check Console Output for errors.'
        }
    }
}
