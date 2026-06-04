pipeline{
    agent any
    stages{
        stage('checkout'){
            steps{

            git 'https://github.com/Arnavsingh008/jenkinsdemo.git'
            }
        }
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