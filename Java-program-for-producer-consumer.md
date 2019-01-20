class
{
  int n;
  boolean valset=false;
  synchronized void put(int i)
  {
    if(valset)
    {
      try
         {
           wait();
         }catch(InterruptedException  e){}
    }//close if
     n=i;
     valset=true;
     sop("put "+n);
     notify();
  }// close put method

  synchronized  int get()
  {
     if(!valset)
      {
        try
           {
            wait();
           }catch(InterruptedException  e){}

      }//if
      else
       {
         sop("get "+n);
         valset=false;
         notify();
       }
       return n;
   }//close get


}//close class

