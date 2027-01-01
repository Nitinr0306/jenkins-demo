pipeline{
  agent any
   stages{
     stage('Build'){
        steps{
            bat 'copy /Y index.html build.html'
        }
     }
     stage('Test'){
       steps{
         bat 'findstr /C:"<h1>" build.html'
       }
     }
     stage('Deploy'){
       steps{
         bat 'copy /Y build.html C:\\JenkinsLab\\site\\index.html'
       }
     }
   }
}
