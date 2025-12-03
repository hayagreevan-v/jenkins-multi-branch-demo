@Library('shared-lib') _

pipeline {
    agent any
    
    stages {
        stage("Demo"){
            steps {
                script {
                    prod.call()
                }
            }
        }
    }
}