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
                    java -version
                    mvn -version
                    docker --version
                    git --version
                '''
            }
        }

        stage('Backend Build') {
            environment {
              JAVA_HOME = '/usr/lib/jvm/java-22-amazon-corretto.x86_64'
              PATH+JAVA22 = '/usr/lib/jvm/java-22-amazon-corretto.x86_64/bin'
               }  
            steps {
                dir('Online Pizza Ordering System - Eureka Server/online_pizza_ordering_system_springboot') {
                    sh '''
                        echo "Building Pizza Store backend with Java 22"
                        java -version
                        mvn clean package -DskipTests
                        ls -lh target/*.jar
                    '''
                }
            }
        }
    }
}
