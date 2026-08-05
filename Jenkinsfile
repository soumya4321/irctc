pipeline {
    agent any
    environment {
        PATH = "/opt/maven/bin:$PATH"
    }
    
    stages {
        stage('cloaning git data') {
            steps {
                git url: 'https://github.com/soumya4321/irctc.git', branch: 'main'
            }
        }
        
        stage('build') {
            steps {
                sh 'mvn clean install'
            }
        }
    }
}
