pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "🔨 Building the application"
                sh '''
                    mvn clean package
                '''
            }
        }

        stage('Docker Image') {
            steps {
                echo "🐳 Building Docker image"
                sh '''
                    docker build -t myapp:latest .
                '''
            }
        }
    }
}
