pipeline {
    agent any
    
    tools {
        maven '3.9.11'
    }

    stages {
        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Build and Package') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar'
            }
        }
    }
    post {
        always {
            echo 'Pipeline finished.'
        }
        success {
            echo 'Build successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
