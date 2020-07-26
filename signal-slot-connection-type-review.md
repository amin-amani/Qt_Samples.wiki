```
int main(int argc, char *argv[])
{
    QCoreApplication a(argc, argv);
    Worker*worker=new Worker();
    Worker*worker2=new Worker();
    Listener *listener=new Listener();
    QObject::connect(worker,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::AutoConnection);
    QObject::connect(worker2,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::AutoConnection);
    qDebug()<<"auto sample";
    bool result= QThreadPool::globalInstance()->tryStart(worker);
    result= QThreadPool::globalInstance()->tryStart(worker2);

    return a.exec();
}
```
auto connection result
```
work start 0x7f74d0396700
work start 0x7f74cfb95700
work done 0x7f74d0396700
work done 0x7f74cfb95700
delete worker
print start
delete worker
print end
print start
print end
```
DirectConnection
```
work start 0x7f16b3c87700
work start 0x7f16b3486700
work done 0x7f16b3c87700
work done 0x7f16b3486700
print start
print start
print end
print end
delete worker
delete worker
```
QueuedConnection
```
work start 0x7f2e684b9700
work start 0x7f2e67cb8700
work done 0x7f2e684b9700
work done 0x7f2e67cb8700
delete worker
print start
delete worker
print end
print start
print end
```
BlockingQueuedConnection
```
work start 0x7fd0217d7700
work start 0x7fd020fd6700
work done 0x7fd0217d7700
print start
work done 0x7fd020fd6700
print end
print start
delete worker
print end
delete worker
```
no connection or uniq
```
work start 0x7feb02cee700
work start 0x7feb024ed700
work done 0x7feb02cee700
work done 0x7feb024ed700
delete worker
delete worker
print start
print end
print start
print end
```