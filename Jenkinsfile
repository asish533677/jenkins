pipeline{
    agent {
        label 'Roboshop'
    }
    stages{
        stage('build'){
            steps{
                echo "Building"
            }
        }
        stage('Test'){
            steps{
                echo "Testing"
            }
        }
        steps('Deploy'){
            steps{
                echo "Deployed"
            }
        }
    }
}