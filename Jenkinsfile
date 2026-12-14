
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
        DOCKER = "C:\\Users\\Prajwal M R\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
        PYTHON = "C:\\Users\\Prajwal M R\\AppData\\Local\\Programs\\Python\\Python313\\python.exe"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build Test') {
            steps {
                bat '"%PYTHON%" app.py'
            }
        }

        stage('3. Build and Tag Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS! Docker image built and pushed to local registry.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
