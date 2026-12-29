
pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t flappy-bird:latest .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f flappy-bird-app || true

                    docker run -d \
                    --name flappy-bird-app \
                    --restart unless-stopped \
                    -p 8081:80 \
                    flappy-bird:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Flappy Bird deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
