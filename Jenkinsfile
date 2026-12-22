
pipeline {
    agent any

    environment {
        DOCKER = "C:\\Users\\kampa\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe"
    }

    stages {
        stage('Build') {
            steps {
                bat '"%DOCKER%" build -t localhost:5000/student-demo-app:latest .'
            }
        }

        stage('Push') {
            steps {
                bat '"%DOCKER%" push localhost:5000/student-demo-app:latest'
            }
        }
    }
}
