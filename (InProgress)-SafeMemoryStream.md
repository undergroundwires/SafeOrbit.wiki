**`SafeMemoryStream`** is a [FIFO](https://en.wikipedia.org/wiki/FIFO_(computing_and_electronics)) stream where it'll clear all of the read and written data. [Read more about FIFO on wiki]((InProgress))

** Your input buffer will be cleared on writing: **
```C#`
    using(var stream = new SafeMemoryStream())
    {
         var buffer = new byte[] {5, 10, 15, 20, 25, 30};
         sut.Write(buffer,0, buffer.Length); //input buffer will be cleared after its written
    }
```

** Your stream will be cleared on reading: **
```C#`
    using(var stream = new SafeMemoryStream())
    {
         var buffer = new byte[] {5, 10, 15, 20, 25, 30};
         sut.Write(buffer,0, buffer.Length);
         var firstThreeBytes = new byte[3];
         sut.Read(firstThreeBytes ,0, 3); // The first three bytes in the buffer will be cleared and the length of the stream will be reduced directly after those bytes are read.
    }
```