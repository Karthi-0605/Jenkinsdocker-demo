pipeline {
    agent any

    stages {

        stage('Verify Repository') {
            steps {
                sh 'ls -la'
            }
        }

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

    }
}