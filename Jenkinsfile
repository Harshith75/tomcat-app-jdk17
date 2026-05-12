pipeline {
    agent any
    tools {
        maven 'm3'
        jdk 'jdk17'
    }

    stages {
        stage('Build') {
            steps {
                cleanWs()
                git branch: 'main', url: 'https://github.com/Harshith75/tomcat-app-jdk17.git'
                sh 'mvn -Dmaven.test.failure.ignore=true clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh "docker build -t harshithdockerhub/newapp30:${BUILD_NUMBER} ."
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhubuandp', 
                                                 usernameVariable: 'U', 
                                                 passwordVariable: 'P')]) {
                    // Login securely
                    sh 'echo $P | docker login -u $U --password-stdin'
                    
                    // Push image
                    sh "docker push harshithdockerhub/newapp30:${BUILD_NUMBER}"
                }
            }
        }
    }
}
