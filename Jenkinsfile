
pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps { bat 'docker build -t localhost:5000/student-demo-app:latest .' }
        }
        stage('Push') {
            steps { bat 'docker push localhost:5000/student-demo-app:latest' }
        }
    }
}
