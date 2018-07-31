- data
  - data.labels  % cell string list of variable fields in data
  - data.time  % time vector of simulation
  - data.('state_variable_name')  % matrix of each state variable
  - data.('varied_variable_name')  % scalar/vector of each varied variable containing values used in this sim
  - data.varied  % cell string list of varied variable names (also are fields in data)
  - data.stimulator_options  % the options used in dsSimulate call
  - data.model
    - data.model.parameters  % also found in parameters.mat
    - data.model.fixed_variables
    - data.model.functions
    - data.model.monitors
    - data.model.state_variables
    - data.model.ODEs % structure of ordinary differential equations
    - data.model.ICs  % structure of initial conditions
    - data.model.conditionals  % conditional if statements, e.g. spike monitoring
    - data.model.linker
    - data.model.comments
    - data.model.specifications
    - data.model.namespaces
    - data.model.specification  % spec structure, similar to that which can be passed into dsSimluate
      - data.model.specification.populations
      - data.model.specification.connections
      - data.model.specification.mechanisms


***

_Inspired by feedback from Matt Ning_