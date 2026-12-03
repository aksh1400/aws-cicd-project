pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/aksh1400/aws-cicd-project.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                docker build -t aws-cicd-project:latest .
                '''
            }
        }

        stage('Docker Test') {
            steps {
                sh '''
                docker images aws-cicd-project
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop aws-app || true
                docker rm aws-app || true

                docker run -d \
                  --name aws-app \
                  -p 5000:5000 \
                  --restart unless-stopped \
                  aws-cicd-project:latest
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                sleep 5
                docker ps
                curl -f http://localhost:5000/
                '''
            }
        }
    }
}
