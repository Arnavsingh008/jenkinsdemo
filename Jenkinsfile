pipeline{
    agent any
    stages{
        stage('build docker image'){
            steps{
                bat 'docker build -t jenkinsdemo .'
            }
        }
        stage('run image'){
            steps{
                bat 'docker run -d -p 3000:3000 jenkinsdemo'
            }
        }
    }
}