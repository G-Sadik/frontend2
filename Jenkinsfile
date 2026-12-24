pipeline {
    agent any
    environment {
        SCANNER_HOME = tool 'sonar'
    }
    stages {
        stage('clean') {
            steps {
                cleanWs()
            }
        }
        stage('code') {
            steps {
                git 'https://github.com/G-Sadik/frontend2'
            }
        }
        stage('qat') {
            steps {
                withSonarQubeEnv('sonar') {
                    sh """$SCANNER_HOME/bin/sonar-scanner \
                    -Dsonar.projectName=frontendv3 \
                    -Dsonar.projectKey=frontendv3"""
                }
            }
        }
        stage('dp-check') {
            steps {
                dependencyCheck additionalArguments: '--scan ./', odcInstallation: 'dp-check', nvdCredentialsId: 'nvd-key'
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }
        stage('image_build') {
            steps {
                sh 'docker build -t sadik18/frontend:v3 .'
            }
        }
        stage('img_scan') {
            steps {
                sh 'trivy image sadik18/frontend:v3'
            }
        }
        stage('img_push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'dockerhub') {
                        sh 'docker push sadik18/frontend:v3'
                    }
                }
            }
        }
        stage('deploy') {
            steps {
                sh '''
                    docker rm -f f2 || true
                    docker run -d --name f2 -p 2000:80 sadik18/frontend:v3
                '''
            }
        }
    }
}
