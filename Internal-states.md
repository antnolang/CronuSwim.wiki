The software is continuously switching between these three possible states:

## Waiting

The system is only waiting for the signal that makes it to change to _Reading_ status.

## Reading

The system is reading the data from the accelerometer and the gyroscope and storing them in a finite matrix. Once the matrix is full, it is classified and marked with a timestamp. Next, the classification and the timestamp are stored in other vectors and finally, the matrix is cleared so that the system can keep reading more data.

The classification define the type of movement detected processing the data stored in the matrix, which could be:
* START
* FINISH
* OTHER

The timestamp is the average timestamp in which the data in the matrix has been recorded.

The whole reading process is repeated indefinitely until the signal makes the system to change to _Processing_ status.

## Processing

The vectors where the classification and timestamps of every matrix has been stored, are processed to get a time estimation. The estimation is printed and the vectors are cleared before switching the status to _Waiting_ again.