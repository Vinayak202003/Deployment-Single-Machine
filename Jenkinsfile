pipeline {
    agent any

    tools {
        maven "maven"
    }

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/Vinayak202003/Deployment-Single-Machine.git'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Image') {
            steps {
                sh 'docker build -t vhvinayak/project3 .'
            }
        }

        stage('Docker Image Push') {
            steps {
                withCredentials([string(credentialsId: 'dockerhub', variable: 'dockerhub')]) {
                    sh 'echo "$dockerhub" | docker login -u vhvinayak --password-stdin'
                    sh 'docker push vhvinayak/project3:latest'
                }
            }
        }

        stage('Kubernetes Deployment') {
            steps {
                sh 'kubectl apply -f k8s-deploy.yml'
                sh 'kubectl rollout restart deployment/mavenwebappdeployment'
                sh 'kubectl rollout status deployment/mavenwebappdeployment'
            }
        }
    }
}
