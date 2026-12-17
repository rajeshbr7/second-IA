pipeline {
    agent any

    tools {
        // Must match the exact Maven & JDK names in Jenkins -> Manage Jenkins -> Tools
        jdk 'JDK 25'
        maven 'Maven-3'
    }

    environment {
        DOCKER_IMAGE = 'yourdockerusername/second-ia'
        DOCKER_TAG   = "${env.BUILD_NUMBER}"
        SONAR_SERVER = 'SonarQube-Server' // Must match Manage Jenkins -> System -> SonarQube servers
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com'
            }
        }

        stage('Build & Test') {
            steps {
                // Uses 'bat' for Windows Jenkins agents
                bat 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONAR_SERVER}") {
                    bat 'mvn sonar:sonar'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // 'dockerhub-credentials' must be a Username/Password credential in Jenkins
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials1', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'docker login -u %DOCKER_USER% -p %DOCKER_PASS%'
                    bat "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                    bat "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }

    post {
        always {
            // Clean up local Docker images on Windows
            bat "docker rmi ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest 2>nul || exit /b 0"
        }
    }
}
