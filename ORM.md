# ORM

Get on `/challenge/<id>`

Return the challenge with id

***

Post on `/challenge/`

Add a challenge with id

| Parameters | Description | Extra information |
|---|---|---|
| title[string]  | The title of the challenge  |   |
|  timeLimit[double] |  The time limit of the challenge |  |
|  memoryLimit[int]| The memory limit of the challenge  |   |
|  inputs[list of files]| The inputs of the challenge  |   |
|  outputs[list of files]| The outputs of the challenge  |   |