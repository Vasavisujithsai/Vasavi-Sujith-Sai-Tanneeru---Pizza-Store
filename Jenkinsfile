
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

                    echo "Trivy version:"
                    trivy --version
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

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    echo "Scanning backend image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        pizza-backend:${BUILD_NUMBER}

                    echo "Scanning frontend image..."

                    trivy image \
                        --severity HIGH,CRITICAL \
                        --exit-code 1 \
                        pizza-frontend:${BUILD_NUMBER}

                    echo "Trivy security scan completed successfully"
                '''
            }
        }
    }
}

