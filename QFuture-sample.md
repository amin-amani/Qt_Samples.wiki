
if we call the run function multiple times before finishing the previous call , all task will be executed in order. I still don't know what 

the task number limitation maybe it's about system resources. 

```
void aFunctionWithArguments(int arg1, double arg2)
{

QThread::msleep(2000);
qDebug()<<arg1<<arg2;

}

void MainWindow::on_pushButton_clicked()
{
QFuture<void> future = QtConcurrent::run(aFunctionWithArguments, 1, 2);
}
```