pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main', credentialsId: '52130840-5579-4ad1-8d90-52c36275b39f', url: 'git@github.com:minghuirac/week3-jenkins.git'
            }
        }

        stage('Read File') {
            steps {
                sh 'cat file.txt'
            }
        }
        
        stage('Run Python Script') {
            steps {
                sh 'python3 main.py'
            }
        }
    }
}
