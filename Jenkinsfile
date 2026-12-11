
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Unit Tests') {
            steps {
                sh 'bash ./mvnw clean verify'
            }
            post {
                always {
                    junit(
                        testResults: 'target/surefire-reports/*.xml',
                        allowEmptyResults: true
                    )
                }
            }
        }

        stage('Integration Tests') {
            steps {
                dir('ci') {
                    sh '''
                        podman --remote compose up \
                            --build \
                            --exit-code-from postman
                    '''
                }
            }
        }
    }

    post {
        always {
            dir('ci') {
                sh '''
                    podman --remote compose down \
                        --volumes \
                        --remove-orphans || true
                '''
            }
        }

        success {
            echo 'All pipeline stages completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}

