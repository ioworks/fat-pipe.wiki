# FatPipe

High Performance Pooled-Thread Library

FatPipe is a [library](https://github.com/ioworks/fat-pipe/releases) for operating on a high volume of data in very latency sensitve applications.   For a low-latency application receiving, processing, and distributing data quickly is the highest priority.  In many cases, there will be a lot of data to work with, so it has to also be able to handle all the volume while still performing consistently. To do this, FatPipe [increases the girth](How It Works) of the messaging pipe to allow more data and shorten the latency while maintaining concurrency.

FatPipe supplies simple [interfaces](http://ioworks.github.io/fat-pipe/api/) to receive data, handle processing of that data, and consumption of that data.  This removes the complexity and difficulty from your own code.