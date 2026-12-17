pipeline {
    agent any

    tools {
        // Must match the Maven installation name in Jenkins -> Manage Jenkins -> Tools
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
                // Compiles code, runs JUnit tests, generates JaCoCo report, and creates target/second-IA.jar
                sh 'mvn clean package'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv("${SONAR_SERVER}") {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${DOCKER_IMAGE}:${DOCKER_TAG} -t ${DOCKER_IMAGE}:latest ."
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                // 'dockerhub-credentials' must be a Username/Password credential in Jenkins
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }

    post {
        always {
            // Clean up local Docker images to save disk space on the Jenkins agent
            sh "docker rmi ${DOCKER_IMAGE}:${DOCKER_TAG} ${DOCKER_IMAGE}:latest || true"
        }
    }
}
