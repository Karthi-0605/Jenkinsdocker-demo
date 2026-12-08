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
                sh '''
                export DOCKER_BUILDKIT=0
                docker build -t springboot-demo .
                '''
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f springboot-app || true

                docker run -d \
                --name springboot-app \
                -p 8081:8080 \
                springboot-demo
                '''
            }
        }
        stage('Push Image') {
            steps {
                sh 'docker tag springboot-demo:latest karthi0605/springboot-demo:v1'
                sh 'docker push karthi0605/springboot-demo:v1'
            }
        }

        stage('Deploy to K8s') {
            steps {
                sh 'kubectl apply -f k8s/deployment.yaml'
                sh 'kubectl apply -f k8s/service.yaml'
            }
        }

    }
}