Internet is required to build the docker image. This will pull the repositories + package them in the image.

1. Start docker desktop

2. Go to folder with dockerfile and the scripts

3. docker build -t <imagename> .

After step3, internet is no longer required.

4. docker save --output <name.tar> <imagename>
 
5. scp the .tar file over 

6. Go to directory in linux. This directory should have the pdf files required.

7. sudo docker load < nameoftar.tar

8. sudo docker images

This will list out the images. Check to ensure the tar that you loaded now has the image. The name should be <imagename>from step 3

9. To run the pdf compare:
sudo docker container run -v $(pwd):$(pwd) <nameofimage> -f $(pwd)/<pdf1name> $(pwd)/<pdf2name>

This will print out the result

10. To run the pdf to image: 
sudo docker container run -v $(pwd):$(pwd) <nameofimage> -f $(pwd)/<pdfname> -p <pagenumber> -o <outputDirectory>

This will place an image file in the outputDirectory. To place the output file in the current working directory, simply put $(pwd) for <outputDirectory>. Otherwise, you can make a new directory and place it there.

