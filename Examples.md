# Examples
You can use some of our example networks to test everything out.
* [`rede_pecas.txt`](https://github.com/p3rsephone/SO-Project/wiki/Examples#industrial-parts-control)
* [`rede_notas.txt`](https://github.com/p3rsephone/SO-Project/wiki/Examples#grades-processing)

## Industrial parts control
We imagined a factory that makes certain parts which have to be in a specific size interval. It can have up to 3% defective parts, and if the number gets any higher the machines have to stop so that they can be put under maintenance. If there are 10 defected parts in a row (which shouldn't normally happen), the machines also get shutdown.
Actual network:
```
node 1 const 300:350:id
node 2 window 2 sum 200000
node 3 filter 1 < 3
node 4 filter 1 >= 3
node 5 filter 1 > 4
node 6 filter 1 <= 4
node 7 tee trash.txt
node 8 tee accepted.txt
node 9 window 1 sum 6000
node 10 const 6000
node 11 filter 7 == 8
node 12 const 0
node 13 const 1
node 14 window 7 sum 10
node 15 const 10
node 16 filter 8 == 9
node 17 spawn pkill -f ./controller
node 18 const accepted
node 19 const defective
node 20 tee log.txt
connect 1 2
connect 2 3 4
connect 4 5 6
connect 6 8
connect 8 18
connect 3 7
connect 5 7
connect 7 9 13 19
connect 9 10
connect 10 11
connect 11 17
connect 8 12
connect 12 14
connect 13 14
connect 14 15
connect 15 16
connect 16 17
connect 18 20
connect 19 20
```
Each of the parts will be labeled with its condition (`accepted`/`rejected`) and saved in a file `log.txt`. 
Example of a `log.txt`:
```
330:1:300:350:id:0:accepted
332:1:300:350:id:1:accepted
351:1:300:350:id:2:defective 
328:1:300:350:id:3:accepted
344:1:300:350:id:4:accepted
298:1:300:350:id:5:defective 
301:1:300:350:id:6:accepted
300:1:300:350:id:7:accepted
323:1:300:350:id:8:accepted
348:1:300:350:id:9:accepted
355:1:300:350:id:10:defective
325:1:300:350:id:11:accepted
```

## Grades processing
We considered juniors of our own degree. We wanted to automatically process the students' grades, separating them by class. So our network will separate the inputs by class, indicating if a student had a passing grade (`Passou`) or not (`NaoPassou`). We also calculate a total average of the grades. 
Actual network:
```

de 1 const Notas
node 2 const MediaTotal
node 3 window 3 avg 400
node 4 tee Notas.txt
node 5 const 1:2:3:4:5:6:10
node 6 filter 3 >= 12
node 7 filter 3 < 12
node 8 filter 2 == 6
node 9 filter 2 == 7
node 10 filter 2 == 8
node 11 filter 2 == 9
node 12 filter 2 == 10
node 13 filter 2 == 11
node 14 const Passou
node 15 const NaoPassou
node 16 const Fim
node 17 tee EE.txt
node 18 tee CP.txt
node 19 tee SO.txt
node 20 tee POO.txt
node 21 tee LI.txt
node 22 tee Opcao.txt
node 23 const 18
node 24 filter 3 >= 13
node 25 const ProvaOral
node 26 tee ProvaOral.txt
node 27 spawn gedit Notas.txt
connect 1 2 5 27
connect 2 3
connect 3 4
connect 5 6 7
connect 6 14 23
connect 7 15
connect 14 16
connect 15 16
connect 16 8 9 10 11 12 13
connect 8 17
connect 9 18
connect 10 19
connect 11 20
connect 12 21
connect 13 22
connect 23 24
connect 24 25
connect 25 26
```
We've also selected the ones whose grade is 18 or better and added them to a separate list (`ProvaOral.txt`) , to do an oral presentation. 
Example of a `ProvaOral.txt` file:
```
Laura_Martins:3:18:Aluno:Notas:(...):ProvaOral
Joao_Sousa:3:20:Aluno:Notas:(...):ProvaOral
Carlos_Mendes:3:19:Aluno:Notas:(...):ProvaOral
```
In the end, you will obtain 8 text files, 6 of them with the grade of all the students of that particular class (`LI.txt`, `SO.txt`, `POO.txt`, `EE.txt`, `Opção.txt`, `CP.txt`), one that has all the students that will have to do an oral presentation (`ProvaOral.txt`) and one that has the grades for all the classes, indicating the total grade average.
Example of a class file:
```
Hugo_Costa:3:15:Aluno:Notas:(...):Passou:Fim
Marco_Abreu:3:8:Aluno:Notas:(...):NaoPassou:Fim
Rui_Peixoto:3:10:Aluno:Notas:(...):Passou:Fim
Laura_Martins:3:18:Aluno:Notas:(...):Passou:Fim
Diana_Silva:3:7:Aluno:Notas:(...):NaoPassou:Fim
Joao_Sousa:3:20:Aluno:Notas:(...):Passou:Fim
Maria_Gomes:3:17:Aluno:Notas:(...):Passou:Fim
Rafael_Oliveira:3:6:Aluno:Notas:(...):10:NaoPassou:Fim
Filipa_Cunha:3:9:Aluno:Notas:(...):NaoPassou:Fim
Carlos_Mendes:3:19:Aluno:Notas:(...):Passou:Fim
```