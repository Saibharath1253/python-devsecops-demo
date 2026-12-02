
pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_REPO = 'saiappan/python-devsecops-demo'
        IMAGE_TAG = "${BUILD_NUMBER}"
        SONAR_PROJECT_KEY = 'python-devsecops-demo'
    }

    stages {

        // 1. Checkout
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // 2. SonarQube Static Code Analysis
        stage('SAST - SonarQube') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                              -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                              -Dsonar.sources=. \
                              -Dsonar.exclusions=**/__pycache__/** \
                              -Dsonar.sourceEncoding=UTF-8
                        """
                    }
                }
            }
        }

        // 3. Quality Gate
        stage('SonarQube Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // 4. Docker Build
        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                      -t $DOCKERHUB_REPO:$IMAGE_TAG \
                      -t $DOCKERHUB_REPO:latest .
                '''
            }
        }

        // 5. Trivy Security Scan
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    echo "Starting Trivy image scan..."

                    trivy image \
                      --exit-code 1 \
                      --severity HIGH,CRITICAL \
                      --no-progress \
                      $DOCKERHUB_REPO:$IMAGE_TAG
                '''
            }
        }

        // 6. Push to Docker Hub
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                          --username "$DOCKER_USER" \
                          --password-stdin

                        docker push $DOCKERHUB_REPO:$IMAGE_TAG
                        docker push $DOCKERHUB_REPO:latest

                        docker logout
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'All security checks passed. Image pushed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }

        always {
            sh 'docker image prune -f || true'
        }
    }
}
