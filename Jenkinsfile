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
                bat 'python -m venv .venv_ci && .venv_ci\\Scripts\\pip install -q --no-cache-dir -r requirements.txt && .venv_ci\\Scripts\\pytest -v'
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'docker login -u %%DOCKER_USER%% -p %%DOCKER_PASS%%'
                    bat 'docker build -t %%DOCKER_IMAGE%%:%%BUILD_NUMBER%% -t %%DOCKER_IMAGE%%:latest .'
                    bat 'docker push %%DOCKER_IMAGE%%:%%BUILD_NUMBER%%'
                    bat 'docker push %%DOCKER_IMAGE%%:latest'
                }
            }
        }
    }
}
