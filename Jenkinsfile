pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'juninho2003/convertisseur-temperature'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/HamzaMasterZed/convertisseur-temperature.git'
            }
        }

        stage('Test') {
            steps {
                sh 'python3 -m venv .venv_ci && .venv_ci/bin/pip install -q --no-cache-dir -r requirements.txt && .venv_ci/bin/pytest -v'
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'docker login -u "$DOCKER_USER" -p "$DOCKER_PASS"'
                    sh 'docker build -t "$DOCKER_IMAGE:$BUILD_NUMBER" -t "$DOCKER_IMAGE:latest" .'
                    sh 'docker push "$DOCKER_IMAGE:$BUILD_NUMBER"'
                    sh 'docker push "$DOCKER_IMAGE:latest"'
                }
            }
        }
    }
}