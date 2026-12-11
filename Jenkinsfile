pipeline {
    agent any

    stages {
        stage('Build Image') {
            steps {
                dir('/opt/jenkins-project') {
                sh 'docker build -t my-nginx-app .'
            }
        }
        }
        stage('Remove Old Container') {
            steps {
                sh 'docker rm -f my-running-nginx || true'
            }
        }

        stage('Run New Container') {
            steps {
                sh 'docker run -d --name my-running-nginx -p 8081:80 my-nginx-app'
            }
        }
    }
}
