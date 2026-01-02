pipeline{
    ageant any
    stages{
        stage('build'){
            step{
                sh '''
                    mvn clean package
                '''
            }
        stage('docker image'){
            step{
                sh '''
                    docker build -t myapp:latest
                '''
            }
        }
        }
    }
}