In Capital Flow Stochastic Lot Sizing the system state at time `t` is described by the available stock and capital at the end of the period.

We begin by implementing state descriptor `CF_StateDescriptor`.

##

    package jsdp.app.inventory.capital;

    import jsdp.sdp.State;

    public class CF_StateDescriptor extends State{

       private static final long serialVersionUID = 1L;
   
       private int inventory;
       private int capital;

       public CF_StateDescriptor(int period,
                                 int inventory,
                                 int capital) {
          super(period);
          this.inventory = inventory;
          this.capital = capital;
       }

       @Override
       public boolean equals(Object state) {
          if(state instanceof CF_StateDescriptor){
             return this.period == ((CF_StateDescriptor) state).period &&
                    this.inventory == ((CF_StateDescriptor) state).inventory &&
                    this.capital == ((CF_StateDescriptor) state).capital;
          }else
             return false;
       }

       @Override
       public int hashCode() {
          String hash = "SD";
          hash = (hash + period) + "_I" + 
                 this.inventory + "C_" +
                 this.capital;
          return hash.hashCode();
       }
   
       @Override
       public String toString(){
          String out = "";
          out = "Period: " + period + "\t" + 
                "Inventory: " + this.inventory + "\t" +
                "Capital: " + this.capital;
          return out;
       }
   
       public int getCapital(){
          return this.capital;
       }
   
       public int getInventory(){
          return this.inventory;
       }
    
    }

Next, we implement state `CF_State`

    package jsdp.app.inventory.capital;

    import jsdp.sdp.State;

    public class CF_State extends State {
   
       private static final long serialVersionUID = 1L;
   
       private static int minInventory;
       private static int maxInventory;
       private static int minCapital;
       private static int maxCapital;

       public static void setStateBoundaries(int minInventory,
                                             int maxInventory,
                                             int minCapital,
                                             int maxCapital){
          CF_State.minInventory = minInventory;
          CF_State.maxInventory = maxInventory;
          CF_State.minCapital = minCapital;
          CF_State.maxCapital = maxCapital;
       }
         
       public static int getMinInventory(){
          return CF_State.minInventory;
       }
   
       public static int getMaxInventory(){
          return CF_State.maxInventory;
       }
   
       public static int getMinCapital(){
          return CF_State.minCapital;
       }
   
       public static int getMaxCapital(){
          return CF_State.maxCapital;
       }
   
       private int inventory;
       private int capital;
   
       public CF_State(CF_StateDescriptor descriptor) {
          super(descriptor.getPeriod());
          this.inventory = descriptor.getInventory();
          this.capital = descriptor.getCapital();
       }
   
       public int getInventory(){
          return this.inventory;
       }
   
       public int getCapital(){
          return this.capital;
       }

       @Override
       public boolean equals(Object state) {
          if(state instanceof CF_State)
             return this.period == ((CF_State) state).period &&
                    this.inventory == ((CF_State) state).inventory &&
                    this.capital == ((CF_State) state).capital;
          else 
             return false;
       }

       @Override
       public int hashCode() {
          String hash = "S";
          hash = (hash + period) + "_I" + 
                 this.inventory + "_C" +
                 this.capital;
          return hash.hashCode();
       }
   
       @Override
       public String toString(){
          String out = "";
          out = "Period: " + period + "\t" + 
                "Inventory: " + this.inventory + "\t" +
                "Capital: " + this.capital;
          return out;
       }
    }

Next, we implement state space `CF_StateSpace`

    package jsdp.app.inventory.capital;

    import java.util.ArrayList;
    import java.util.Iterator;
    import java.util.function.Function;

    import jsdp.sdp.Action;
    import jsdp.sdp.HashType;
    import jsdp.sdp.State;
    import jsdp.sdp.StateSpace;

    public class CF_StateSpace extends StateSpace<CF_StateDescriptor> {
   
       public CF_StateSpace(int period,
                            Function<State, ArrayList<Action>> buildActionList,
                            HashType hashType,
                            int stateSpaceSizeLowerBound, 
                            float loadFactor){
          super(period, hashType, stateSpaceSizeLowerBound, loadFactor);
          CF_StateSpace.buildActionList = buildActionList;
       }
   
       public CF_StateSpace(int period,
                            Function<State, ArrayList<Action>> buildActionList,
                            HashType hashType){
          super(period, hashType);
          CF_StateSpace.buildActionList = buildActionList;
       }
   
       public boolean exists(CF_StateDescriptor descriptor){
          return states.get(descriptor) != null;
       }
   
       public State getState(CF_StateDescriptor descriptor){
          State value = states.get(descriptor);
          if(value == null){
             State state = new CF_State(descriptor);
             this.states.put(descriptor, state);
             return state;
          }else
             return (CF_State) value;
       }
   
       public Iterator<State> iterator() {
          throw new NullPointerException("Method not implemented");
       }
    }

Next, we generate the action `CF_Action`

    package jsdp.app.inventory.capital;

    import java.util.stream.IntStream;

    import jsdp.sdp.Action;
    import jsdp.sdp.State;

    public class CF_Action extends Action{
   
       private static final long serialVersionUID = 1L;
   
       int orderQuantity;
   
       public CF_Action(State state,
                        int orderQuantity){
          super(state);
          this.orderQuantity = orderQuantity;
       }
   
       public int getOrderQuantity(){
          return this.orderQuantity;
       }

       @Override
       public boolean equals(Object action) {
          // TODO Auto-generated method stub
          return false;
       }

       @Override
       public int hashCode() {
          // TODO Auto-generated method stub
          return 0;
       }
   
       @Override
       public String toString(){
          return null;
       }
   
       public static IntStream generateOrderQuantities(CF_State state){
          return IntStream.range(0, CF_State.getMaxInventory() - state.getInventory()); 
       }
    }

Next, we introduce functional interface `ImmediateValueFunction`

    package jsdp.app.inventory.capital;

    @FunctionalInterface
    public interface ImmediateValueFunction<S, A, I, D> {
       public D apply (S initialState, A action, I randomOutcome);
    }

Next, we introduce transition probability class `CF_TransitionProbability`

    package jsdp.app.inventory.capital;

    import java.util.ArrayList;
    import java.util.Collections;
    import java.util.Random;
    import java.util.stream.IntStream;

    import jsdp.sdp.Action;
    import jsdp.sdp.State;
    import jsdp.sdp.TransitionProbability;
    import jsdp.sdp.impl.univariate.SamplingScheme;
    import umontreal.ssj.probdist.Distribution;

    public class CF_TransitionProbability extends TransitionProbability {
   
       Distribution[] distributions;
       double[] supportLB;
       double[] supportUB;
       double truncationQuantile = 0.99;
   
       SamplingScheme samplingScheme;
       int sampleSize;
       double reductionFactorPerStage;
   
       CF_StateSpace[] stateSpace;
       ImmediateValueFunction<State, Action, Integer, Double> immediateValueFunction;
       
       public CF_TransitionProbability(Distribution[] distributions,
                                       ImmediateValueFunction<State, Action, Integer, Double> immediateValueFunction,
                                       CF_StateSpace[] stateSpace,
                                       SamplingScheme samplingScheme,
                                       int sampleSize,
                                       double reductionFactorPerStage){
          this.distributions = distributions;
          this.supportLB = IntStream.iterate(0, i -> i + 1)
                                    .limit(distributions.length)
                                    .mapToDouble(i -> distributions[i].inverseF(1-truncationQuantile))
                                    .toArray();
          this.supportUB = IntStream.iterate(0, i -> i + 1)
                                    .limit(distributions.length)
                                    .mapToDouble(i -> distributions[i].inverseF(truncationQuantile))
                                    .toArray();
          this.immediateValueFunction = immediateValueFunction;
          this.stateSpace = stateSpace;
          this.samplingScheme = samplingScheme;
          this.sampleSize = sampleSize;
          this.reductionFactorPerStage = reductionFactorPerStage;
       }
   
       @Override
       public double getTransitionProbability(State initialState, Action action, State finalState) {
          int demand = ((CF_State) initialState).getInventory() + ((CF_Action) action).orderQuantity - ((CF_State) finalState).getInventory();
          double probability = this.distributions[initialState.getPeriod()].cdf(demand)-this.distributions[initialState.getPeriod()].cdf(demand-1);
          return probability;
       }
   
       @Override
       public ArrayList<State> generateFinalStates(State initialState, Action action) {
          ArrayList<State> finalStates = new ArrayList<State>();
          for(int demand = 0; demand < this.supportUB[initialState.getPeriod()]; demand++){
             CF_StateDescriptor descriptor = new CF_StateDescriptor(initialState.getPeriod() + 1,
                                                                ((CF_State) initialState).getInventory() + ((CF_Action) action).orderQuantity - demand,
                                                                    ((CF_State) initialState).getCapital() + (int) Math.round(this.immediateValueFunction.apply(initialState, action, new Integer(demand))));
             finalStates.add(this.stateSpace[initialState.getPeriod() + 1].getState(descriptor));
          }
      
          if(this.samplingScheme == SamplingScheme.NONE)
             return finalStates;
          else if(this.samplingScheme == SamplingScheme.SIMPLE_RANDOM_SAMPLING){
             Random rnd = new Random(12345);
             Collections.shuffle(finalStates, rnd);
             int reductionFactor = (int) Math.pow(reductionFactorPerStage, initialState.getPeriod());
             return new ArrayList<State>(finalStates.subList(0, this.sampleSize/reductionFactor < 1 ? 1 : Math.min(this.sampleSize/reductionFactor, finalStates.size())));
          }else{
             throw new NullPointerException("Method not implemented");
          }
       }
   
       @Override
       public ArrayList<State> getFinalStates(State initialState, Action action) {
          throw new NullPointerException("Method not implemented");
       }
    }

Finally, we introduce the main class `CapitalFlow`

    package jsdp.app.inventory.capital;

    import java.util.ArrayList;
    import java.util.function.Function;
    import java.util.stream.Collectors;
    import java.util.stream.IntStream;

    import org.apache.logging.log4j.LogManager;
    import org.apache.logging.log4j.Logger;

    import jsdp.sdp.Action;
    import jsdp.sdp.HashType;
    import jsdp.sdp.State;
    import jsdp.sdp.impl.univariate.SamplingScheme;
    import umontreal.ssj.probdist.Distribution;
    import umontreal.ssj.probdist.PoissonDist;

    public class CapitalFlow {
   
       static final Logger logger = LogManager.getLogger(CapitalFlow.class.getName());
   
       double K = 15;
       double v = 1;
       double S = 5;
       double h = 1;
       double p = 2;
       double b = 0.2;
   
       double lambda[] = {8,7,6,5,4,3};  
   
       int maxOrderQuantity = 20;
   
       int initialInventory = 0;
       int initialCapital = 20;
   
       CF_ForwardRecursion recursion;
   
       private CF_ForwardRecursion buildModel(){
          /*******************************************************************
           * Model definition
           */
      
          // State space
          CF_Action.setMaxOrderQuantity(maxOrderQuantity);
      
          // Actions
          Function<State, ArrayList<Action>> buildActionList = s -> {
             CF_State state = (CF_State) s;
             ArrayList<Action> feasibleActions = new ArrayList<Action>();
             feasibleActions.addAll(CF_Action.generateOrderQuantities(state).mapToObj(action -> new CF_Action(state, action)).collect(Collectors.toList()));
             return feasibleActions;
          };
      
          // Immediate Value Function
      
          jsdp.sdp.ImmediateValueFunction<State, Action, Double> immediateValueFunction = (initialState, action, finalState) -> {
             CF_State is = (CF_State) initialState;
             CF_Action a = (CF_Action) action;
             CF_State fs = (CF_State) finalState;
             int demand = is.getInventory() + a.getOrderQuantity() - fs.getInventory();
         
             double revenue = this.S*Math.min(demand + Math.max(-is.getInventory(), 0), a.getOrderQuantity() + Math.max(is.getInventory(), 0));
             double orderingCost = a.getOrderQuantity() > 0 ? this.K + a.getOrderQuantity()*this.v : 0;
             double inventoryCost = this.h*Math.max(fs.getInventory(), 0) + this.p*Math.max(-fs.getInventory(), 0);
             double borrowingCost = this.b*Math.max(-fs.getCapital(), 0);
             return revenue - orderingCost - inventoryCost - borrowingCost;
          };
      
          // Immediate Value Function
      
          ImmediateValueFunction<State, Action, Integer, Double> immediateValueFunctionRandomOutcome = (initialState, action, demand) -> {
             CF_State is = (CF_State) initialState;
             CF_Action a = (CF_Action) action;
             int finalInventory = is.getInventory() + a.getOrderQuantity() - demand;
         
             double revenue = this.S*Math.min(demand + Math.max(-is.getInventory(), 0), a.getOrderQuantity() + Math.max(is.getInventory(), 0));
             double orderingCost = a.getOrderQuantity() > 0 ? this.K + a.getOrderQuantity()*this.v : 0;
             double inventoryCost = this.h*Math.max(finalInventory, 0) + this.p*Math.max(-finalInventory, 0);
         
             int finalCapital = is.getCapital() + (int) Math.round(revenue - orderingCost - inventoryCost);
         
             double borrowingCost = this.b*Math.max(-finalCapital, 0);
             return revenue - orderingCost - inventoryCost - borrowingCost;
          };
      
          /**
           * THashMap
           */
          int stateSpaceSizeLowerBound = 10000000;
          float loadFactor = 0.8F;
          double discountFactor = 1.0;
      
          Distribution[] distributions = IntStream.iterate(0, i -> i + 1)
                                                  .limit(lambda.length)
                                                  .mapToObj(i -> new PoissonDist(lambda[i]))
                                                  .toArray(Distribution[]::new);
      
          /**
           * Sampling scheme
           */
          SamplingScheme samplingScheme = SamplingScheme.NONE;
          int sampleSize = 50;                                     // This is the sample size used to determine a state value function
          double reductionFactorPerStage = 5;
      
          CF_ForwardRecursion recursion = new CF_ForwardRecursion(distributions,
                                                                  immediateValueFunction,
                                                                  immediateValueFunctionRandomOutcome,
                                                                  buildActionList,
                                                                  discountFactor,
                                                                  HashType.HASHTABLE,
                                                                  stateSpaceSizeLowerBound,
                                                                  loadFactor,
                                                                  samplingScheme,
                                                                  sampleSize,
                                                                  reductionFactorPerStage);
          return recursion;
       }
   
       public void runInstance(){
          recursion = buildModel();
      
          int period = 0;
      
          CF_StateDescriptor initialState = new CF_StateDescriptor(period, 
                                                                   initialInventory,
                                                                   initialCapital);
      
          recursion.runForwardRecursionMonitoring(((CF_StateSpace)recursion.getStateSpace()[initialState.getPeriod()]).getState(initialState));
          double EFC = recursion.getExpectedCapital(initialState) + initialCapital;
          long percent = recursion.getMonitoringInterfaceForward().getPercentCPU();
          logger.info("---");
          logger.info("Expected final capital: "+EFC);
          logger.info("Optimal initial action: "+recursion.getOptimalAction(initialState).toString());
          logger.info("Time elapsed: "+recursion.getMonitoringInterfaceForward().getTime());
          logger.info("Cpu usage: "+percent+"% ("+Runtime.getRuntime().availableProcessors()+" cores)");
          logger.info("---");
       }
   
       public static void main(String args[]){
          CapitalFlow cf = new CapitalFlow();
          cf.runInstance();
       }
    }

Sample output

    14:53:01.013 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - ---
    14:53:01.016 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - Expected final capital: 79.92752690267801
    14:53:01.016 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - Optimal initial action: Period: 0	Order quantity: 16
    14:53:01.016 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - Time elapsed: 25
    14:53:01.016 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - Cpu usage: 192% (4 cores)
    14:53:01.016 [main] INFO  jsdp.app.inventory.capital.CapitalFlow - ---

The complete code for this example can be found [here](https://github.com/gwr3n/jsdp/tree/master/jsdp/src/main/java/jsdp/app/inventory/capital).