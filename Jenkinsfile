pipeline {
    agent any

    stages {

        stage('Verify Repository') {
            steps {
                sh 'echo "Hello Buddy from Jenkins"'
                sh 'pwd'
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