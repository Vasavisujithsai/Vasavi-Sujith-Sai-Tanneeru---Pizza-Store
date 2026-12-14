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
                '''
            }
        }
    }
}
