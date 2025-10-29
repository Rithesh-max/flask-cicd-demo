pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                echo "Cloning the repository..."
                git 'https://github.com/Rithesh-max/flask-cicd-demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "Building Docker image..."
                sh 'docker build -t flask-cicd-demo .'
            }
        }

        stage('Run Docker Container') {
            steps {
                echo "Running Docker container..."
                sh '''
                docker stop flask-cicd-demo || true
                docker rm flask-cicd-demo || true
                docker run -d -p 5000:5000 --name flask-cicd-demo flask-cicd-demo
                '''
            }
        }

        stage('Health Check') {
            steps {
                echo "Checking if Flask app is running..."
                sh 'sleep 5 && curl -f http://localhost:5000 || exit 1'
            }
        }
    }

    post {
        success {
            echo "✅ Deployment successful!"
        }
        failure {
            echo "❌ Deployment failed!"
        }
    }
}
