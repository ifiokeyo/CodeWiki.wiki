   import numpy as np
   import abc


   class Graph(abc.ABC):
        def __init__(self, numVertices, directed=False):
              self.numVertices = numVertices
              self.directed = directed

        @abc.abstractmethod
        def add_edge(self, v1, v2, weight):
              pass

        @abc.abstractmethod
        def get_adjacent_vertices(self, v):
              pass

        @abc.abstractmethod
        def get_indegree(self, v):
              pass

        @abc.abstractmethod
        def get_edge_weight(self, v1, v2):
              pass

        @abc.abstractmethod
        def display(self):
              pass



   class AdjacencyMatrixGraph(Graph):
        def __init__(self, numVertices, directed=False):
              super(AdjacencyMatrixGraph, self).__init__(numVertices, directed) 

             # this can be written as super().__init__(numVertices, directed)
              
              self.matrix = np.zeros((numVertices, directed))

        def add_edge(self, v1, v2, weight=1):
              if v1 >= self.numVertices or v2 >= self.numVertices or v1 < 0 or v2 < 0:
                   raise ValueError('Vertices {} and {} are out of bounds'.format(v1, v2))
           
              if weight < 1:
                   raise ValueError('An edge cannot have weight less than 1')

              self.matrix[v1][v2] = weight

              if directed == False:
                   self.matrix[v2][v1] = weight

        def get_adjacent_vertices(self, v):
              if v < 0 or v >= self.numVertices:
                   raise ValueError('Cannot access vertex {}'.format(v))

              adjacent_vertices = []

              for i in range(self.numVertices):
                   if self.matrix[v][i] > 0:
                         adjacent_vertices.append(i)
           
              return adjacent_vertices

        def get_adjacent_vertices(self, v):
              if v < 0 or v >= self.numVertices:
                   raise ValueError('Cannot access vertex {}'.format(v))

              indegree = 0

              for i in range(self.numVertices):
                   if self.matrix[i][v] > 0:
                       indegree += 1
           
              return indegree






















