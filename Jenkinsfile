pipeline
{
 agent any
 
tools
{
 gradle 'gradle'
}
stages
{
 stage('Checkout')
 {
  steps{
  git branch:'master',url:'https://github.com/rajeevbr360/gradle1.git'
  }
 }
 stage('Build')
 {
 steps
 {
  sh 'gradle build'
  }
 }
 stage('Test')
 {
  steps
  {
   sh 'gradle test'
   }
  }
 stage('Run Application')
 {
  steps
  {
  sh 'gradle run'
  }
 }
}

