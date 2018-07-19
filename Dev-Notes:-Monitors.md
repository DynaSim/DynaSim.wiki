* monitors with no right-hand side are left blank in model structure through to dsWriteDynasimSolver
  * these so far must be a 1) spike monitor or a 2) function name monitor
    * set on line 624 `isempty(monitor_expression{i}) && isfield(model.functions,monitor_names{i})`
    * will insert function definition from model struct and trim off any args.