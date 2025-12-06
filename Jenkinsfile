pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/virunaik/Demo-git.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
                // Example for Java
                // sh 'mvn clean package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                // Example
                // sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                // Example deployment command
                // sh 'scp target/app.jar user@server:/opt/app/'
            }
        }
    }

    post {
        success {
            echo ' Pipeline executed successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
    }
}

