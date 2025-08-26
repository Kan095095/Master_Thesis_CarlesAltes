Epochs = 10.000

Batch size = 32

Learning rate = 1e-3

Learning rate decay = No

Decoder layers = 4



 	    nn.Linear(3, 32),

            nn.ReLU(),

            nn.Linear(32, 64),

            nn.ReLU(),

            nn.Linear(64, 128),

            nn.ReLU(),

            nn.Linear(128, 100)



**X Normalized by row**



Final loss = 0.008

