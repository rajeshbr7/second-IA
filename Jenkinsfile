pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_IMAGE = 'rajesh1907/second-ia1'
        IMAGE_TAG    = 'latest'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test') {
            steps {
                bat 'mvn -B clean verify'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-global-token', variable: 'SONAR_TOKEN')]) {
                    bat 'mvn -B sonar:sonar -Dsonar.host.url=http://localhost:9000 -Dsonar.login=%SONAR_TOKEN%'
                }
            }
        }

        stage('Docker Hub Build and Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-rw',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% -t %DOCKER_IMAGE%:%BUILD_NUMBER% .
                        if errorlevel 1 exit /b 1
                        echo %DOCKER_TOKEN%| docker --config "%WORKSPACE%\\.docker" login -u %DOCKER_USER% --password-stdin
                        if errorlevel 1 exit /b 1
                        docker --config "%WORKSPACE%\\.docker" push %DOCKER_IMAGE%:%IMAGE_TAG%
                        if errorlevel 1 exit /b 1
                        docker --config "%WORKSPACE%\\.docker" push %DOCKER_IMAGE%:%BUILD_NUMBER%
                        if errorlevel 1 exit /b 1
                        docker --config "%WORKSPACE%\\.docker" logout
                    '''
                }
            }
        }
    }

    post {
        always {
            bat "docker rmi %DOCKER_IMAGE%:%IMAGE_TAG% %DOCKER_IMAGE%:%BUILD_NUMBER% 2>nul || exit /b 0"
        }
        success {
            echo 'Build, SonarQube analysis, and Docker image push completed successfully.'
        }
        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
