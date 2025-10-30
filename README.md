 # Three--tier-docker
 
 
 apt update && apt install docker.io -y
 
    2  git clone https://github.com/abhipraydhoble/ThreeTier-Using-Docker.git
    
    3  ls
    
    4  cd ThreeTier-Using-Docker/
    
    5  ls
    
    6  cd Database/
    
    7  docker build -t database_image .
    
    8  docker images
    
    9  docker run -itd --name db-cont -p 3306:3306 database_image:latest
   
   10  docker ps
   
   11  cd ..
   
   12  cd Backend/
   
   13  docker build -t backend_image .
   
   14  ls
   
   15  docker images
   
   16  docker rmi  0eae
   
   17  docker images
   
   
   18  docker build -t tomcat .
   
   19  tomcat start
   
   20  apt install tomcat -y
   
   21  docker build -t tomcat .
   
   22  docker images
   
   23  docker rmi 7ea9
   
   24  cd ..
   
   25  docker build -t tomcat .
   
   26  ls
   
   27  cd Backend/
   
   28  ls
   
   29  docker build -t tomcat.
   
   30  docker build -t tomcat .
   
   31  docker images
   
   32  docker rmi f295
   
   33  cd ..
   
   34  docker inspect ce00
   
   35  cd Database/
   
   36  docker inspect ce00
   
   37  docker ps
   
   38  docker inspect be28
   
   39  cd ..
   
   40  cd Backend/
   
   41  ls
   
   42  vim context.xml
   
   43  docker build -t tomcat .
   
   44  vim Dockerfile
   
   45  docker ps
   
   46  docker images
   
   47  docker build -t backend_image .
   
   48  docker images
   
   49  docker ps
   
   50  docker run -itd --name backend_cont -p 8080:8080 backend_image:latest
   
   51  docker ps
   
   52  cd ..
   
   53  cd Frontend/
   
   54  ls
   
   55  vim index.html
   
   56  docker build -t frontend_img .
   
   57  ls
   
   58  docker run -itd --name frontend_cont -p 80:80 frontend_img:latest
   
   59  ls
   
   60  docker ps
   
   61  docker inspect be28
   
   62  apt install clint-server
   
   63  mysql -h 172.17.0.2 -u root -p
   
   64  apt install mysql-client-core-8.0
   
   65  mysql -h 172.17.0.2 -u root -p
   
   66  history
  
