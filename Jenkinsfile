pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', credentialsId: 'sakib-github-auth2', url: 'https://github.com/Sakib58/avg-dhaka-temperature.git'
            }
        }
        stage('Build') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }
        stage('Test') {
            steps {
                bat 'mvn test'
            }
        }
        stage('Build docker image and push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-access-token-id', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                    bat 'docker build -t skb58/avg-dhaka-temperature:latest .'
                    bat 'docker login -u %DOCKER_USERNAME% -p %DOCKER_PASSWORD%'
                    bat 'docker push skb58/avg-dhaka-temperature:latest'
                }
            }
        }
        stage('Deploy to k8s') {
            steps {
                withEnv(["KUBECONFIG=C:\\ProgramData\\Jenkins\\.kube\\config"]) {
                    bat 'kubectl apply -f ./k8s'
                }
            }
        }
    }
}
