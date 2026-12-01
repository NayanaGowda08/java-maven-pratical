

pipeline {
    agent any

    stages {

       stage('checkout') {
           steps {
               echo 'Source code checkout completed'
           }
       }

       stage('Verfiy Environment') {
            steps {
                sh 'java -version'
                sh 'git --version'
                sh 'mvn -version'
            }
       }
       
       stage('Build') {
            steps {
                sh 'mvn clean compile'
            }
       }
  
       stage('Test') {
           steps {
               sh 'mvn test'
           
               }
       }

       stage('package') {
           steps {
               sh 'mvn package -DskipTests'
           }
       } 
   }
 
   post {
       success {
           echo 'CI Pipeline completed successfully!'
        }
 
        failure {
            echo 'CI PIpeline failed. Check logs.'
        }

        always {
            echo 'Pipeline execution finished'
        }
    }
}

         



