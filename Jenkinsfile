pipeline {
    agent any

    stages {

        stage('Checkout Code') {
    steps {
        git branch: 'main',
            url: 'https://github.com/prashanthsb01/employee-project.git'
    }
}

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t employee-web:v2 .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                docker stop employee-container || true
                docker rm employee-container || true
                docker run -d -p 80:80 --name employee-container employee-web:v2
                '''
            }
        }
    }
}
