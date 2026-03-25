pipeline {
    agent any

    tools {
        nodejs 'node'
    }

    environment {
        CI = 'true'
    }

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/Praveenarr/Jenkins.git'
            }
        }

        stage('Install') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Lint') {
            steps {
                sh 'npm run lint || true'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test || true'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }

        stage('Archive') {
            steps {
                archiveArtifacts artifacts: 'dist/**', fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Vite app...'
                // future: AWS / Docker / Nginx
            }
        }
    }
}