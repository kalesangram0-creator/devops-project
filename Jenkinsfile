pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/kalesangram0-creator/devops-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my-devops-app .'
            }
        }

        stage('Test') {
            steps {
                sh 'docker images my-devops-app'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker stop flask-container || true'
                sh 'docker rm flask-container || true'
                sh 'docker run -d --name flask-container -p 8080:5000 my-devops-app'
            }
        }
    }
}
