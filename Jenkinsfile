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

        stage('Upload to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-admin',
                        usernameVariable: 'NEXUS_USER',
                        passwordVariable: 'NEXUS_PASS'
                    )
                ]) {
                    sh '''
                    mvn deploy:deploy-file \
                    -DgroupId=com.example \
                    -DartifactId=spring-boot-complete \
                    -Dversion=0.0.1-SNAPSHOT \
                    -Dpackaging=jar \
                    -Dfile=target/spring-boot-complete-0.0.1-SNAPSHOT.jar \
                    -DrepositoryId=nexus \
                    -Durl=http://172.17.0.2:8081/repository/maven-snapshots/ \
                    -Dusername=$NEXUS_USER \
                    -Dpassword=$NEXUS_PASS
                    '''
                }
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
