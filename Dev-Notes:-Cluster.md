* if cluster flag, the function hierarchy is:
  * dsSimulate
      * dsVary2Modifications
      * dsCreateBatch
          * dsSetupStudy
          * dsGetSolveFile
              * dsWriteDynaSimSolver
                  * dsPropagateFunctions
                  * dsPropagateParameters