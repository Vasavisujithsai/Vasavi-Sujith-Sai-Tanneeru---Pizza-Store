
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Pizza Store source code checked out from GitHub'
            }
        }

        stage('Environment Verification') {
            steps {
                sh '''
                    echo "Checking Jenkins build environment"

                    echo "Java version:"
                    java -version

                    echo "Maven version:"
                    mvn -version

                    echo "Docker version:"
                    docker --version

                    echo "Git version:"
                    git --version

                    echo "AWS CLI version:"
                    aws --version
                '''
            }
        }

        stage('Backend Build') {
            steps {
                withEnv([
                    'JAVA_HOME=/usr/lib/jvm/java-22-amazon-corretto.x86_64',
                    'PATH=/usr/lib/jvm/java-22-amazon-corretto.x86_64/bin:' + env.PATH
                ]) {
                    dir('Online Pizza Ordering System - Eureka Server/online_pizza_ordering_system_springboot') {
                        sh '''
                            echo "Building Pizza Store backend"

                            java -version
                            mvn -version

                            mvn clean package -DskipTests

                            echo "Backend JAR generated:"
                            ls -lh target/*.jar
                        '''
                    }
                }
            }
        }

        stage('Frontend Build') {
            steps {
                withEnv([
                    'PATH=/opt/node-v16.20.2/bin:' + env.PATH
                ]) {
                    dir('Online Pizza Ordering System - Eureka Server/online_pizza_ordering_system_angular') {
                        sh '''
                            echo "Building Pizza Store Angular frontend"

                            node -v
                            npm -v

                            npm ci

                            npm run build -- --configuration production

                            echo "Frontend production build output:"
                            ls -lh dist/angular6-springboot-client/
                        '''
                    }
                }
            }
        }

        stage('Backend Docker Build') {
            steps {
                dir('Online Pizza Ordering System - Eureka Server/online_pizza_ordering_system_springboot') {
                    sh '''
                        echo "Building backend Docker image"

                        docker build \
                            -t pizza-backend:${BUILD_NUMBER} .

                        docker images pizza-backend:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Frontend Docker Build') {
            steps {
                dir('Online Pizza Ordering System - Eureka Server/online_pizza_ordering_system_angular') {
                    sh '''
                        echo "Building frontend Docker image"

                        docker build \
                            -t pizza-frontend:${BUILD_NUMBER} .

                        docker images pizza-frontend:${BUILD_NUMBER}
                    '''
                }
            }
        }

        stage('Push Images to ECR') {
            steps {
                sh '''
                    set -e

                    AWS_REGION="us-east-1"
                    ECR_REGISTRY="301142908948.dkr.ecr.us-east-1.amazonaws.com"

                    echo "Logging in to AWS ECR"

                    aws ecr get-login-password --region ${AWS_REGION} | \
                    docker login \
                        --username AWS \
                        --password-stdin ${ECR_REGISTRY}

                    echo "Tagging backend image"

                    docker tag pizza-backend:${BUILD_NUMBER} \
                        ${ECR_REGISTRY}/pizza-backend:${BUILD_NUMBER}

                    echo "Pushing backend image"

                    docker push \
                        ${ECR_REGISTRY}/pizza-backend:${BUILD_NUMBER}

                    echo "Tagging frontend image"

                    docker tag pizza-frontend:${BUILD_NUMBER} \
                        ${ECR_REGISTRY}/pizza-frontend:${BUILD_NUMBER}

                    echo "Pushing frontend image"

                    docker push \
                        ${ECR_REGISTRY}/pizza-frontend:${BUILD_NUMBER}

                    echo "Both images pushed successfully to ECR"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    set -e

                    echo "Deploying Pizza Store build ${BUILD_NUMBER}"

                    ssh -i /var/lib/jenkins/.ssh/id_ed25519 \
                        -o BatchMode=yes \
                        -o StrictHostKeyChecking=yes \
                        jenkins-deploy@172.31.12.200 \
                        "sudo -n /opt/pizza-deploy/deploy.sh ${BUILD_NUMBER} ${BUILD_NUMBER}"

                    echo "Kubernetes deployment completed successfully"
                '''
            }
        }
    }
}

