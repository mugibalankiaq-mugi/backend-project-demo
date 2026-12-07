pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', credentialsId: 'github-creds', url: 'https://github.com/mugibalankiaq-mugi/backend-project-demo.git'
            }
        }
        stage('Deploy to EC2') {
            steps {
                sshagent(['backend-flow']) {
                    sh """
                    ssh -o StrictHostKeyChecking=no ubuntu@15.207.59.152 '
                    set -e
                    mkdir -p /home/ubuntu/backend-project-demo
                    cd /home/ubuntu/backend-project-demo
                    rm -rf backend-project-demo
                    git clone https://github.com/mugibalankiaq-mugi/backend-project-demo.git
                    cd backend-project-demo
                    sudo docker stop backend-app || true
                    sudo docker rm backend-app || true
                    sudo docker build -t backend-app .
                    sudo docker run -d --name backend-app -p 5001:5000 backend-app
                    '
                    """
                }
            }
        }
    }
}

