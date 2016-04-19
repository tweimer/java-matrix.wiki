Matricces can be constructed in different ways:
# Constructing empty matrix
For rectangular matrices:
<pre>
 Matrix m = new Matrix(3,2);
</pre>
For square matrices:
<pre>
 Matrix m = new Matrix(3);
</pre>
# Constructing matrices from array
Note that this will **not copy** the array!
<pre>
  double[][] array = {{1.,2.,3},{4.,5.,6.},{7.,8.,10.}};
  Matrix A = new Matrix(array);
</pre>
# Constructing identity matrix
For rectangular matrices:
<pre>
Matrix i = Matrix.identity(3,2);
</pre>
For square matrices:
<pre>
 Matrix i = Matrix.identity(3);
</pre>