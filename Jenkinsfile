pipeline{
    agent {
        label 'linux_node'
    }
    tools{
        maven 'mymaven'
    }
    stages{
        stage('Checkout code from GitHub'){
            steps{
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
            }
    }
    stage('Compile the code'){
        steps{
            sh 'mvn compile'
        }
    }
     stage('Review the code'){
        steps{
            sh 'mvn pmd:pmd'
        }
    }
     stage('Test the code'){
        steps{
            sh 'mvn test'
        }
    }
     stage('package the code'){
        steps{
            sh 'mvn package'
        }
    }
    }
    
}