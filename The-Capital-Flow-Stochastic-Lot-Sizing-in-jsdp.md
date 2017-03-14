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
