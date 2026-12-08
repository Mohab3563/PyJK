pipeline {
    agent any

    environment {
        APP_NAME = 'node-web-app'
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${APP_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USERNAME" --password-stdin

                        docker tag ${APP_NAME}:${BUILD_NUMBER} ${DOCKER_USERNAME}/${APP_NAME}:${BUILD_NUMBER}

                        docker push ${DOCKER_USERNAME}/${APP_NAME}:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Run Docker Container') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        docker rm -f ${APP_NAME} || true

                        docker run --name ${APP_NAME} -p 5000:5000 -d ${DOCKER_USERNAME}/${APP_NAME}:${BUILD_NUMBER}

                        docker ps
                    '''
                }
            }
        }
    }
}
