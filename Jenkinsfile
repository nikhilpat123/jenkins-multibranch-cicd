pipeline {
    agent any

    tools {
        nodejs 'NodeJS-7.8.0'
    }

    environment {
        CI = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.IMAGE_NAME = 'nodejs-app-main:latest'
                        env.CONTAINER_NAME = 'node-main'
                        env.HOST_PORT = '3000'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodejs-app-dev:latest'
                        env.CONTAINER_NAME = 'node-dev'
                        env.HOST_PORT = '3001'
                    } else {
                        error("Unsupported branch: ${env.BRANCH_NAME}")
                    }
                }

                sh 'npm install'
                sh 'npm run build'
            }
        }

        stage('Test') {
            steps {
                sh 'CI=true npm test -- --runInBand'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t "$IMAGE_NAME" .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f "$CONTAINER_NAME" || true

                    docker run -d \
                      --name "$CONTAINER_NAME" \
                      -e HOST=0.0.0.0 \
                      -e PORT=3000 \
                      -p "$HOST_PORT:3000" \
                      "$IMAGE_NAME" npm start
                '''
            }
        }
    }
}
