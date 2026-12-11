pipeline {
    agent any

    environment {
        AWS_REGION     = 'us-east-1'
        EKS_CLUSTER    = 'springboot-eks'
        ECR_REGISTRY   = '130280584183.dkr.ecr.us-east-1.amazonaws.com'
        ECR_REPOSITORY = 'springboot-mongodb'
        K8S_NAMESPACE  = 'springboot'
    }

    stages {
        stage('Git checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/bhargavram-s/springboot-mongodb.git'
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
        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t springboot-mongodb:$BUILD_NUMBER .'
                sh 'docker tag springboot-mongodb:$BUILD_NUMBER $ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER'
                // Add Docker build steps here.
            }
        }
        stage('Trivy Scan') {
            steps {
                sh 'trivy image springboot-mongodb:$BUILD_NUMBER'
            }
        }
        stage('ECR PUSH'){
            steps {
                withCredentials([
                    usernamePassword(
                    credentialsId: 'aws-jenkins-creds',
                    usernameVariable: 'AWS_ACCESS_KEY_ID',
                    passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh 'export AWS_DEFAULT_REGION=$AWS_REGION'
                    sh 'aws sts get-caller-identity'
                    sh 'aws ecr get-login-password --region $AWS_REGION |docker login --username AWS --password-stdin $ECR_REGISTRY'
                    sh 'aws ecr describe-repositories --repository-names springboot-mongodb'
                    sh 'docker push $ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER'
                }
            }
        }
        stage('EKS Deployment') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'aws-jenkins-creds',
                        usernameVariable: 'AWS_ACCESS_KEY_ID',
                        passwordVariable: 'AWS_SECRET_ACCESS_KEY'
                    )
                ]) {
                    sh '''
                        export AWS_DEFAULT_REGION=$AWS_REGION

                        # Connect Jenkins to EKS
                        aws eks update-kubeconfig --region $AWS_REGION --name $EKS_CLUSTER

                        # Update application image to the new ECR image
                        sed -i "s|bhargavram2309/springboot-mongodb:latest|$ECR_REGISTRY/$ECR_REPOSITORY:$BUILD_NUMBER|g" springbootweb.yml

                        # Apply Kubernetes resources
                        kubectl apply -f sbcm.yml -n $K8S_NAMESPACE
                        kubectl apply -f sbsecret.yml -n $K8S_NAMESPACE
                        kubectl apply -f springbootweb.yml -n $K8S_NAMESPACE

                        # Check deployment
                        kubectl rollout status deployment/springbootweb-deployment \
                            -n $K8S_NAMESPACE --timeout=180s

                        kubectl get pods -n $K8S_NAMESPACE
                        kubectl get services -n $K8S_NAMESPACE
                    '''
                }
            }
        }
    }
}