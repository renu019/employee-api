pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean verify'
            }
        }
    }

    post {
        success {
            echo 'Employee API CI pipeline completed successfully!'
        }

        failure {
            echo 'Employee API CI pipeline failed. Check the console output.'
        }
    }
}