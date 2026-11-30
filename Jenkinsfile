pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out project'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t kanban-test .'
            }
        }

        stage('Deploy Application') {
            steps {
                bat 'docker run -d --name kanban-ci -p 8083:8080 kanban-test'
            }
        }
    }
}