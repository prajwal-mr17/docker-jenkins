
pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "abh-app"
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('2. Application Build Test') {
            steps {
                bat '"C:\\Users\\Prajwal M R\\AppData\\Local\\Programs\\Python\\Python313\\python.exe" app.py'
            }
        }

       stage('3. Build and Tag Docker Image') {
    steps {
        bat '"C:\\Users\\Prajwal M R\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER% .'
    }
}

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%BUILD_NUMBER%'
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded! Docker image pushed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
