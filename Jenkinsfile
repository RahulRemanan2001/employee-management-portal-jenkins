pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-2'
        AWS_ACCOUNT_ID = '651821641416'
        ECR_REPOSITORY = 'employee-portal'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_NAME = "${ECR_REGISTRY}/${ECR_REPOSITORY}"
        IMAGE = "${IMAGE_NAME}:${BUILD_NUMBER}"
    }

    stages {

        stage('Clone Repository') {
            steps {
                checkout scm
            }
        }

        stage('Build Application') {
            steps {
                sh '''
                    ls -l
                    test -f index.html
                    test -f Dockerfile
                    test -f Jenkinsfile
                    test -f k8s/deployment.yaml
                    test -f k8s/service.yaml

                    echo "Application files verified"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $IMAGE .
                    docker tag $IMAGE $IMAGE_NAME:latest
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    docker rm -f smoke-test || true

                    docker run -d \
                        --name smoke-test \
                        -p 8090:80 \
                        $IMAGE

                    sleep 5
                    curl -f http://localhost:8090
                '''
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                        --region $AWS_REGION | \
                        docker login \
                        --username AWS \
                        --password-stdin $ECR_REGISTRY

                    docker push $IMAGE
                    docker push $IMAGE_NAME:latest

                    docker logout $ECR_REGISTRY
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    ECR_PASSWORD=$(aws ecr get-login-password \
                        --region $AWS_REGION)

                    kubectl create secret docker-registry \
                        ecr-registry-secret \
                        --docker-server=$ECR_REGISTRY \
                        --docker-username=AWS \
                        --docker-password="$ECR_PASSWORD" \
                        --dry-run=client -o yaml | kubectl apply -f -

                    unset ECR_PASSWORD

                    sed "s|IMAGE_PLACEHOLDER|$IMAGE|g" \
                        k8s/deployment.yaml | kubectl apply -f -

                    kubectl apply -f k8s/service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status \
                        deployment/employee-portal \
                        --timeout=120s

                    kubectl get pods
                    kubectl get deployment
                    kubectl get svc
                '''
            }
        }
    }

    post {
        always {
            sh 'docker rm -f smoke-test || true'
        }
    }
}