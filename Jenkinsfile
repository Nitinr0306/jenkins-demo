pipeline{
  agent any
   stages{
     stage('Build'){
        steps{
            sh 'sed "s/BUILD_NO/$BUILD_NUMBER/g" index.html>build.html'
        }
     }
     stage('Test'){
       steps{
         sh 'grep -q Website build.html'
       }
     }
     stage('Deploy'){
       steps{
         sh 'cp build.html /deploy/index.html'
       }
     }
   }
}
