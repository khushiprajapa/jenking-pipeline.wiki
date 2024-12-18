pipeline {
       agent any
       parameters{
    		choice(name : "ENV", choices: ['SIT'], description: "Please specify the ENV.")
    		choice(name : "Release_Name", choices: [your Environment]")

    	    	}
       stages {
           
           stage('Checking Deployment Type') {
               steps {
                   script {
                     if ("${Deployment_Type}" == "Upgrade" ) {
                         echo " #####  Upgrading the Application  ##### "
                     }
                     else {
                         echo " #####  Rolling Back the Application ##### "
                     }
                   }
               }
           }
           stage('Updating Image Tag') {
            steps {
                    echo "##### Updating Image Tag in Helm #####"
                      sh 'sed -i s/tag:.*/tag:" "${Deployment_Image_Tag}/g /var/lib/jenkins/HelmJobs/uat/values.yaml'
                      sh 'echo "${Release_Number}-${Deployment_Image_Tag}"'
                }
            }
            stage('Setting TKG SIT Enviornment') {
                steps {
                    echo "##### Setting TKG SIT Enviornment #####"
                    sh 'cp /var/lib/jenkins/.kube/kubeconfig /var/lib/jenkins/.kube/config'
                    sh 'export KUBECONFIG=/var/lib/jenkins/.kube/config'
                    echo " ##### The current image name and tag is: \n"
                    script {
                            sh 'kubectl get deployment (deployment name)-n (Name Spaces) -o wide --no-headers | cut -d " " -f 23 '
                            echo " ##### The current Release Details: \n"
                            sh 'kubectl get deployment (deployment name)-n (Name Spaces)  -o wide --no-headers | cut -d " " -f 26 '
                           }
                }
            }
            stage('Initiating Deployment of Application') {
                steps {
                    echo "##### Initiating Deployment of Application ######"
                    sh 'kubectl get deployment -n igcb-quantum-coreservices -o wide'
					sh 'helm lint /var/lib/jenkins/HelmJobs/ontainer/k8s/helm-charts/'
					sh 'helm upgrade (Name Spaces) /var/lib/jenkins/HelmJobs//k8s/helm-charts/(Name Spaces)/ -n (Name Spaces)'
					sh 'kubectl get deployment -n (Name Spaces)s -o wide'
                }
                
            }
           stage('Add Data in Deployment Tracker') {
    			steps {			   
    			   build job: 'Utility/', 
    			   parameters: [
    					string(name:"ENV", value: "$ENV"),
    					string(name:"Release_Name", value: "$Release_Name"),
    					string(name:"Release_Number", value: "$Release_Number"),
    					string(name:"Deployment_Name", value: env.JOB_NAME),
    					string(name:"Deployment_Type", value: "$Deployment_Type"),
    					string(name:"Deployment_Image_Tag", value: "$Deployment_Image_Tag"),					
    					booleanParam(name:"Is_DB_Object_Present", value: "$Is_DB_Object_Present"),
    					string(name:"DB_Script_Names", value: "$DB_Script_Names"),
    					string(name:"DB_Execution_SuvidhaID", value: "$DB_Execution_SuvidhaID"),
    					string(name:"Deploy_By", value: "$Deploy_By")	
    			   ]
    		   }
		}
            
   }      
    
}
}
