pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'hello-world-app'
    }

    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/Sechl/app-python.git', branch: 'main'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE}")
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                script {
                    docker.image("${DOCKER_IMAGE}").run('-p 5000:5000')
                }
            }
        }
    }
}