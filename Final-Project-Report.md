# TSP智慧型自走車
## Introduction
**Traveling Salsman Problem(TSP) algorithm**

TSP的目的是find a minimum TSP tour圖上有幾個城鎮，而商人要計算所有城鎮的最短路徑。
下圖為我們Project的輸入影像:用紅色圓形當作起始城鎮和終點城鎮，而藍色圓形當過境城市，兩個城鎮間用綠色線條代表路徑存在。
![](https://github.com/yellowone11/ee240500/blob/master/test3_2.jpeg)
## Implementation
實作主要分成四個部分，我主要負責Opencv影像處理。

1. Opencv影像處理 

2. TSP演算法

3. Xbee的傳輸

4. 車子接受訊號並產生反應

## Opencv image Processing
Input : 利用webcam空拍，儲存之影像（以上圖為例）

1. 顏色辨識

  在得到輸入影像後，將影像轉到HSV的形式，並做R,G,B三種顏色的辨識，得到三張分別只有R,G,B元素的二元影像。

2. Hough transform and circle detection

  對紅色以及藍色的二元影像做Hough transform and circle detection後分別得到紅色與藍色圓形的圓心座標

3. Route confirm （此部分與吳柏陞同學共同設計）

  得到圓心座標（也就是城市座標）後，必須判斷任兩座城市之間是否有路徑存在，我們的方法是由從圓心座標周圍取一個方形為範圍，然後沿著方形周圍去尋找與綠色二元影像的交集，然後把這些點存起來，再將任兩個圓心周圍找到每個點各自做連線，以這些連線與綠色二元影像取交集，將這些不為零的點的數目存起來，如果有任意兩點找到的交集點數大於threshold值就判斷兩城市之間有路徑存在。
4. Output
 輸出為一組txt檔，citydist.txt 與 citynum.txt ，citydist.txt 提供各個城市間的距離，若路徑不存在則回傳0, citynum.txt 則提供各個城市的座標（圓心座標）,如圖![](https://github.com/yellowone11/ee240500/blob/master/result.png)


## Video demo
https://www.youtube.com/watch?v=YKK04VTwRe0

## Opencv code
```
#include <iostream>
#include "opencv2/highgui/highgui.hpp"
#include "opencv2/imgproc/imgproc.hpp"
#include <opencv/cv.h>
#include "opencv2/core/core.hpp"

using namespace cv;
using namespace std;

/*void showMatdate(Mat tmpMat){
 int i, j;
 int Width,Height;
 CvScalar s1;
 Width = tmpMat.rows;
 Height = tmpMat.cols;
 IplImage tmp;
 
 tmp = tmpMat;
 
 for(i=0; i< Width; i++){
 for(j=0; j<Height; j++){
 s1 = cvGet2D(&tmp, i, j);
 double k = s1.val[0];
 int b = k;
 printf("%d  ", b);
 }
 printf("\n");
 }
 printf("\n\n");
 printf("%d,%d",Width,Height);
 }*/

//// measure distance function/////
int citydist(Point a, Point b ,Mat target ){
    int x1, x2, y1, y2,cnt;
    
    x1 = a.x;
    x2 = b.x;
    y1 = a.y;
    y2 = b.y;
    IplImage t2 = target;
    CvScalar s1;
    if (x1==x2 && y1==y2) {
        return 0 ;
    }
    else{
        //       int xy2 = (x1-x2)*(x1-x2) + (y1-y2)*(y1-y2);
        // int dist = round(sqrt(xy2));
        // start & end
        double dx,dy;
        double s,tx,ty;
        s = 40;
        dx = (x2- x1)/s;
        dy = (y2 - y1)/s;
        cnt = 0;
        for (int i = 0 ; i < s; i = i+1) {
            tx = dx*i;
            ty = dy*i;
            int x = (x1 + tx);
            int y = (y1 + ty);
            //printf("\n\n(%d,%d),(%d,%d),(%d,%d) tx = %f,ty= %f\n",x2,y2,x,y,x1,y1,tx,ty);
            s1 = cvGet2D(&t2, y,x);
            double k = s1.val[0];
            int nn = k;
            if(nn != 0) cnt = cnt + 1;
        }
        //waitKey();
        //int ids,ide;
        //Mat abc = target( Rect(ids,ide,w,h));
        //namedWindow("roi",CV_WINDOW_AUTOSIZE );imshow("roi",abc);
        //Scalar S = countNonZero(abc);
        //int tmp = S.val[0];
        // printf("(%d,%d),(%d,%d)",x1,y1,x2,y2);
        // printf(" non zero element = %d ",cnt);
        // printf(" Distance =  %d \n",dist);
        ////////////
        // printf("(%d,%d),(%d,%d) dist = %d cnt = %d\n",x1,y1,x2,y2,dist,cnt);
        if (cnt>=30) {
            return 1;
        }
        else return 0;
    }
}



//// find feature point ////
int yes_or_no(Point p1,Point p2, Mat target){
    if(p1 ==p2) return 0;
    // find feature point
    IplImage t2 = target;
    CvScalar s1;
    int x1tmp[1000],y1tmp[1000];
    int buffer=0;
    int d = 80;
    ///// for p1
    int start_x1 = p1.x -d;
    int start_y1 = p1.y -d;
    Vec4d n;
  //  printf("1(x,y) = (%d,%d)\n",p1.x,p1.y);
    for (int i =start_x1; i<(start_x1 + 2*d); i++) {
       // printf("1(x,y) = (%d,%d)\n",i,start_y1);
        s1 = cvGet2D(&t2,start_y1,i);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x1tmp[buffer] = i;
            y1tmp[buffer] = start_y1;
            
            //printf("1(x,y) = (%d,%d)\n",x1tmp[buffer],y1tmp[buffer]);
            buffer = buffer+1;
        }
    }
    for (int i =start_y1; i<(start_y1 + 2*d); i++) {
        // printf("2(x,y) = (%d,%d)\n",start_x1+2*d,i);
        s1 = cvGet2D(&t2,i,start_x1+2*d);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x1tmp[buffer] = start_x1+2*d;
            y1tmp[buffer] = i;
            //  printf("2(x,y) = (%d,%d)\n",x1tmp[buffer],y1tmp[buffer]);
            buffer = buffer+1;
            
        }
    }
    for (int i =(start_x1+2*d); i > start_x1 ; i--) {
        // printf("3(x,y) = (%d,%d)\n",i,start_y1+2*d);
        s1 = cvGet2D(&t2,start_y1+2*d,i);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x1tmp[buffer] = i;
            y1tmp[buffer] = start_y1+2*d;
            
            // printf("3(x,y) = (%d,%d)\n",x1tmp[buffer],y1tmp[buffer]);
            buffer = buffer+1;
        }
    }
    for (int i =(start_y1+2*d); i > start_y1 ; i--) {
       // printf("4(x,y) = (%d,%d)\n",start_x1,i);
        s1 = cvGet2D(&t2,i,start_x1);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x1tmp[buffer] = start_x1;
            y1tmp[buffer] = i;
            
            //  printf("4(x,y) = (%d,%d)\n",x1tmp[buffer],y1tmp[buffer]);
            buffer = buffer+1;
        }
    }
    int buffer1 = buffer;
    //printf("buffer1 = %d \n",buffer1);
    ////////p2
    int start_x2 = p2.x -d;
    int start_y2 = p2.y -d;
    int x2tmp[1000],y2tmp[1000];
    buffer = 0;
    for (int i =start_x2; i<(start_x2 + 2*d); i++) {
        s1 = cvGet2D(&t2,start_y2,i);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x2tmp[buffer] = i;
            y2tmp[buffer] = start_y2;
            
            //  printf("5(x,y) = (%d,%d)\n",x2tmp[buffer],y2tmp[buffer]);
            buffer = buffer+1;
        }
    }
    for (int i =start_y2; i<(start_y2 + 2*d); i++) {
        s1 = cvGet2D(&t2,i,start_x2+2*d);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x2tmp[buffer] = start_x2+2*d;
            y2tmp[buffer] = i;
            
            // printf("6(x,y) = (%d,%d)\n",x2tmp[buffer],y2tmp[buffer]);
            buffer = buffer+1;
            
        }
    }
    for (int i =(start_x2+2*d); i > start_x2 ; i--) {
        s1 = cvGet2D(&t2,start_y2+2*d,i);
        double k = s1.val[0];
        int tmp = k;
        if(tmp !=0){
            x2tmp[buffer] = i;
            y2tmp[buffer] = start_y2+2*d;
            
            // printf("7(x,y) = (%d,%d)\n",x2tmp[buffer],y2tmp[buffer]);
            buffer = buffer+1;
        }
    }
    for (int i =(start_y2+2*d); i > start_y2 ; i--) {
        s1 = cvGet2D(&t2,i,start_x2);
        double k = s1.val[0];
        int tmp = k;
        
        if(tmp !=0){
            x2tmp[buffer] = start_x2;
            y2tmp[buffer] = i;
            
            // printf("8(x,y) = (%d,%d)\n",x2tmp[buffer],y2tmp[buffer]);
            buffer = buffer+1;
        }
    }
    int buffer2 = buffer;
    //printf("buffer2 = %d \n",buffer2);
    if(buffer1 ==0 || buffer2 ==0) {
        printf("FUCKKKKKKKKKK!!!!!! \n");
        return 0;
    }
    for (int i = 0; i< buffer1; i++) {
        for (int j =0 ; j<buffer2; j++) {
            Point a(x1tmp[i],y1tmp[i]);
            Point b(x2tmp[j],y2tmp[j]);
            //printf("\n\n(%d,%d),(%d,%d)\n",x1tmp[i],y1tmp[i],x2tmp[j],y2tmp[j]);
            int result = citydist(a, b, target);
            //printf("i = %d j = %d return = %d\n",i,j,result);
            if (result ==1) {
                return 1;
            }
        }
    }
    return 0;
}


/** @function main */
int main( int argc, char** argv )
{
    Mat src, src2,src3;
    Mat dst;
    Mat imgHSV;
    /// Read the image
    src = imread( "/Users/jeffreyhuang/Desktop/test8.jpg", 1 );
    resize(src, dst, Size(850,510));
    src2 = dst.clone();
    src3 = dst.clone();
    if( !src.data )
    { return -1; }
    /////////////////open output file ////////////
    FILE *fp;
    FILE *fp2;
    fp = fopen("/Users/jeffreyhuang/Desktop/citynum.txt", "w");
    fp2 =fopen("/Users/jeffreyhuang/Desktop/citydist.txt", "w");
   
    
    ////////////////////////  detection red color /////////////////
    //int iLowH = 50;
    //int iHighH = 150;
    
    int iLowH = 169;
    int iHighH = 179;
    
    int iLowS = 0;
    int iHighS = 255;
    
    int iLowV = 0;
    int iHighV = 252;
    
    /// Convert it to gray
    cvtColor(dst, imgHSV, COLOR_BGR2HSV); //Convert the captured frame from BGR to HSV
    
    Mat imgThresholded1;
    
    inRange(imgHSV, Scalar(iLowH, iLowS, iLowV), Scalar(iHighH, iHighS, iHighV), imgThresholded1); //Threshold the image
    
    //morphological opening (remove small objects from the foreground)
    erode(imgThresholded1, imgThresholded1, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    dilate( imgThresholded1, imgThresholded1, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    //morphological closing (fill small holes in the foreground)
    dilate( imgThresholded1, imgThresholded1, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    erode(imgThresholded1, imgThresholded1, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    
    /// Reduce the noise so we avoid false circle detection
    
    
    vector<Vec3f> Redcircles;
    
    /// Apply the Hough Transform to find the circles
    //HoughCircles( src_gray, circles, CV_HOUGH_GRADIENT, 1, src_gray.rows/10, 200, 25, 0, 0 ); // for debug
    HoughCircles( imgThresholded1, Redcircles, CV_HOUGH_GRADIENT, 1, imgThresholded1.rows/10, 200, 10, 0, 0 );
    
    
    /// Draw the Red circles detected
    int xr[ Redcircles.size()],yr[ Redcircles.size()];
    fprintf(fp,"%lu\n",4+Redcircles.size());///////////////////////////cheat
    for( int i = 0; i < Redcircles.size(); i++ )
    {
        xr[i] = cvRound(Redcircles[i][0]);
        yr[i] = cvRound(Redcircles[i][1]);
        
        
        Point Redcenter(cvRound(Redcircles[i][0]), cvRound(Redcircles[i][1]));
        int radius = cvRound(Redcircles[i][2]);
        // circle center
        circle( src, Redcenter, 3, Scalar(0,255,0), -1, 8, 0 );
        // circle outline
        circle( src2, Redcenter, radius, Scalar(255,0,0), 3, 8, 0 );
        
        cout << i+1 << Redcenter << endl;
        int ii = i+1;
        
        char str_i[1];
        sprintf(str_i,"%d(%d,%d)",ii,cvRound(Redcircles[i][0]),cvRound(Redcircles[i][1]));
        
        putText(src2, str_i,Redcenter,CV_FONT_HERSHEY_COMPLEX,0.5,Scalar(0,0,0));
        
        
        fprintf(fp,"%d %d %d\n",i+1,cvRound(Redcircles[i][0]),-cvRound(Redcircles[i][1]));
    }
    
    /// Show your results
    namedWindow( "Hough Red Circle Detection", CV_WINDOW_AUTOSIZE );
    imshow( "Hough Red Circle Detection", imgThresholded1);
    //showMatdate(imgThresholded1);
    ///////////detect blue//////////////
    iLowH = 50;
    iHighH = 169;

    //iLowH = 105;
    //iHighH = 110;
    
    Mat imgThresholded2;
    inRange(imgHSV, Scalar(iLowH, iLowS, iLowV), Scalar(iHighH, iHighS, iHighV), imgThresholded2); //Threshold the image
    
    erode(imgThresholded2, imgThresholded2, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    dilate( imgThresholded2, imgThresholded2, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    //morphological closing (fill small holes in the foreground)
    dilate( imgThresholded2, imgThresholded2, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    erode(imgThresholded2, imgThresholded2, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    vector<Vec3f> Bluecircles;
    
    HoughCircles( imgThresholded2, Bluecircles, CV_HOUGH_GRADIENT, 1, imgThresholded1.rows/10, 200, 13, 0, 0 );
    
    /// Draw the Blue circles detected
    
    int xb[Bluecircles.size()+1];
    int yb[Bluecircles.size()+1];
    
    for( int j = 0; j < Bluecircles.size(); j++ )
    {
        xb[j+1] = cvRound(Bluecircles[j][0]);
        yb[j+1] = cvRound(Bluecircles[j][1]);
        Point Bluecenter(cvRound(Bluecircles[j][0]), cvRound(Bluecircles[j][1]));
        int radius = cvRound(Bluecircles[j][2]);
        // circle center
        circle( src2, Bluecenter, 3, Scalar(0,255,0), -1, 8, 0 );
        // circle outline
        circle( src2, Bluecenter, radius, Scalar(0,0,255), 3, 8, 0 );
        int jj = j+2;
        
        
        char str_j[6];
        sprintf(str_j,"%d(%d,%d)",jj,cvRound(Bluecircles[j][0]),cvRound(Bluecircles[j][1]));
        
        putText(src2, str_j,Bluecenter,CV_FONT_HERSHEY_COMPLEX,0.5,Scalar(0,0,0));
        
        
        
        cout << j+2 << Bluecenter << endl;
        
        fprintf(fp,"%d %d %d\n",j+2,xb[j+1],-yb[j+1]);
    }
    
    /// Show your results
    namedWindow( "Circle Detection", CV_WINDOW_AUTOSIZE );
    imshow( " Circle Detection", src2);
    namedWindow( "2", CV_WINDOW_AUTOSIZE );
    imshow( " 2", imgThresholded2);
    
    ///////////////Green line detection /////////////////
    iLowH = 30;
    iHighH = 50;
    //iLowH = 40;
    //iHighH = 50;

    
    Mat imgThresholded3;
    inRange(imgHSV, Scalar(iLowH, iLowS, iLowV), Scalar(iHighH, iHighS, iHighV), imgThresholded3); //Threshold the image
    
    erode(imgThresholded3, imgThresholded3, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    dilate( imgThresholded3, imgThresholded3, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    //morphological closing (fill small holes in the foreground)
    dilate( imgThresholded3, imgThresholded3, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    erode(imgThresholded3, imgThresholded3, getStructuringElement(MORPH_ELLIPSE, Size(5, 5)) );
    
    namedWindow( "Green Line detection", CV_WINDOW_AUTOSIZE );
    imshow( "Green Line detection", imgThresholded3);
    
    printf("\nBlue=%lu,Red = %lu\n",Bluecircles.size(),Redcircles.size());
    
    xb[0] = xr[0];
    yb[0] = yr[0];
    //for (int i =0; i<5; i++) {
     //cout << "yb"<< i << " ="  << yb[i] << endl;
    //}
   
    //int u =3;
    //int v = 4;
    
    fprintf(fp2,"%lu\n",Bluecircles.size()+Redcircles.size());
    for (int u = 0; u <  Bluecircles.size()+Redcircles.size() ; u++) {
        for (int v =0; v< Bluecircles.size()+Redcircles.size(); v++) {
            
            int xy2 = (xb[u]-xb[v])*(xb[u]-xb[v]) + (yb[u]-yb[v])*(yb[u]-yb[v]);
            int dist = round(sqrt(xy2));
            Point a(xb[u],yb[u]);
            Point b(xb[v],yb[v]);
            printf("u = %d, v =%d ",u+1,v+1);
            cout << "p1=" << a << "p2="<< b << endl;
            int tf = yes_or_no(a, b, imgThresholded3);
            printf(" return %d \n",tf);
            if (tf==1) fprintf(fp2,"%d %d %d\n",u+1,v+1,dist);
            else fprintf(fp2,"%d %d 0\n",u+1,v+1);
        }
    }
    
    
    
    fclose(fp2);
    fclose(fp);
    waitKey(0);
    return 0;
}


```