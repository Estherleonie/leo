
pipeline {

    agent any

    tools {
        maven 'Maven-3.10.2'
    }

    stages {

        stage('Clone Repo') {
            steps {
                echo 'Cloning GitHub Repository'

                git branch: 'main',
                    url: 'https://github.com/Estherleonie/leo.git'
            }
        }

        stage('Maven Build') {
            steps {
                echo 'Building Java Application using Maven'

                sh 'mvn -B clean package'
            }
        }
    
        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t leo-app:1.0 .'
            }
    
        }
    }
  
    post {
        success {
            echo 'CI Pipeline completed successfully!'
        }

        failure {
            echo 'CI Pipeline failed. Please check the console output.'
        }

        always {
            archiveArtifacts artifacts: 'target/*.jar',
                             allowEmptyArchive: true
        }
    }
}
        
