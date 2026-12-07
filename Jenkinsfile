pipeline {

    agent any

    tools {
        maven 'Maven3'
    }

    stages {

        stage('Build Application') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Check JAR') {
            steps {
                sh 'ls -la target'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t springboot-demo .'
            }
        }

    }
}