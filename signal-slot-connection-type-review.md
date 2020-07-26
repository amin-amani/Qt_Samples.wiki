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
//    QObject::connect(worker,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::DirectConnection);
//    QObject::connect(worker2,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::DirectConnection);
//    QObject::connect(worker,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::QueuedConnection);
//    QObject::connect(worker2,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::QueuedConnection);
//    QObject::connect(worker,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::BlockingQueuedConnection);
//    QObject::connect(worker2,SIGNAL(DoWork(QString)),listener,SLOT(Print(QString)),Qt::BlockingQueuedConnection);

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