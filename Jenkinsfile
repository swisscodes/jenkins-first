pipeline {
    agent any
    
    stages {
        stage('Setup') {
            steps {
                echo 'Preparing environment...'
            }
        }
        
        stage('Build') {
            steps {
                sh 'chmod +x ./build.sh && ./build.sh'
            }
        }
        
        stage('Test') {
            steps {
                sh 'sh chmod +x ./test/sh && ./test/sh'
            }
        }

        stage('Deploy') {
            steps {
                sh 'chmod +x ./deploy.sh && ./deploy.sh'
            }
        }
    }
}
