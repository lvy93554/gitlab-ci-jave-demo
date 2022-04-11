pipeline {
    environment {
        appName = "myapp/spring-boot-helloworld"
        appVersion = "v0.9.3"
        registry = "https://harbor.linux98.com/"
        registryCredential = "harbor-myapp-ci-admin"
        dockerImage = ""
    }
    agent {
        kubernetes {
            inheritFrom 'maven-and-docker'
        }
    }
    stages {
        stage('Source') {
            steps {
                git branch: 'develop', url: 'http://gitlab.linux98.com:8080/root/test.git'
            }
        }
        stage('Build') {
            steps {
                container('maven'){
                    sh 'mvn clean test package'
                }
            }
        }
        stage('Build app image'){
            steps {
                container('docker'){
                    script {
                        dockerImage = docker.build appName + ":" + appVersion
                    }
                }
            }
        }
        stage('Push app image') {
            steps {
                container('docker'){
                    script{
                        docker.withRegistry( registry, registryCredential ){
                            dockerImage.push()
                        }
                    }
                }
            }
        }
    }
}
