pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Verify Repository') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn --version'
                sh 'mvn clean package'
            }
        }

    }
}