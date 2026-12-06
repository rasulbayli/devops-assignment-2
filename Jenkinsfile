pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Verify tools') {
            steps {
                sh 'java -version'
                sh 'git --version'
                sh 'docker --version'
            }
        }
    }
}
