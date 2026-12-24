
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'Dockerhub-Credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    echo "Docker Hub username: ${DOCKER_USER}"
                    echo "Docker Hub password: ${DOCKER_PASS}"
                }
            }
        }

        stage('Test') {
            steps {
                echo 'testing the application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'deploying the application...'
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
        }
        success {
            echo 'Pipeline succeeded'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}
