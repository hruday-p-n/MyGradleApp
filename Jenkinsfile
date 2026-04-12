pipeline {
    agent any  // Use any available agent

    tools {
        gradle 'Gradle'  // Must match the Gradle installation name in Jenkins
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/hruday-p-n/MyGradleApp.git'
            }
        }

        stage('Build') {
            steps {
                sh 'gradle clean build'  // Build project
            }
        }

        stage('Test') {
            steps {
                sh 'gradle test'  // Run tests
            }
        }

        stage('Run Application') {
            steps {
                // Run the generated JAR (adjust name if needed)
                sh 'java -jar build/libs/MyMavenApp-1.0-SNAPSHOT.jar'
            }
        }
    }

    post {
        success {
            echo 'Build and deployment successful!'
        }
        failure {
            echo 'Build failed!'
        }
    }
}
