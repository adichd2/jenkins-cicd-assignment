
pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
                echo 'Checkout completed successfully!'
            }
        }

        stage('Build') {
            steps {
                echo 'Starting project build...'
                echo 'Building application...'
                echo 'Build completed successfully!'
            }
        }

        stage('Test') {
            steps {
                echo 'Starting testing...'
                echo 'Running application tests...'
                echo 'All tests passed successfully!'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Starting deployment...'
                echo 'Deploying application...'
                echo 'Deployment completed successfully!'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
