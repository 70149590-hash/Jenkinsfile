pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/70149590-hash/Jenkinsfile.git',
                    credentialsId: 'github-token'
            }
        }

        stage('Build') {
            steps {
                echo 'Building on macOS...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing on macOS...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying on macOS...'
            }
        }
    }
}
