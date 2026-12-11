pipeline {
    agent any
    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/bhargavram-s/springboot-mongodb.git'
            }
        }
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Sonarscan') {
            steps {
                withSonarQubeEnv('SonarQube') {
                sh 'mvn sonar:sonar'
                }
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t springboot-mongodb:$BUILD_NUMBER .'
            }
        }
        stage('Trivy Scan') {
            steps {
                sh 'trivy image springboot-mongodb:$BUILD_NUMBER'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(credentialsId: 'dockerhub-creds', 
                    usernameVariable: 'DOCKER_USERNAME',
                    passwordVariable: 'DOCKER_PASSWORD')]) {
                sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                sh 'docker tag springboot-mongodb:$BUILD_NUMBER $DOCKER_USERNAME/springboot-mongodb:$BUILD_NUMBER'
                sh 'docker push $DOCKER_USERNAME/springboot-mongodb:$BUILD_NUMBER'
                    }
            }
        }
        stage('Deploy to GKE') {
            steps {
                sh 'gcloud container clusters get-credentials springboot --zone us-central1-a'
                sh 'sed -i "s|bhargavram2309/springboot-mongodb:latest|bhargavram2309/springboot-mongodb:$BUILD_NUMBER|g" springbootweb.yml'
                sh 'kubectl apply -f sbcm.yml && kubectl apply -f sbsecret.yml && kubectl apply -f springbootweb.yml'              
            }
        }
    }
    post
    {
        success {
            echo "Build $BUILD_NUMBER succeeded"
        }
        failure{
            echo "Build $BUILD_NUMBER failed"
        } 
        always{
            cleanWs()
        }
    }
}