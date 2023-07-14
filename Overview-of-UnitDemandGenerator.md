# Problem, Purpose, and Objective
The Problem, Purpose, and Objective (PP&O) of UnitDemandGenerator is to address the ***Problem*** that realistic demand generation is necessary for increasing realism for logistics-based wargames. As such, the ***Purpose*** of UnitDemandGenerator is to provide realistic demand generation for each class of supply depending on unit size and conflict state. The ***Objective*** is then to provide quantitative demand data output for logistics-based wargames.

# Code Breakdown
MassCasualty is broken up into 10 distinct parts, present in the code in this order.
* Imports
* File Structure
* Variables
* Data Definition
* Data Storage
* Outputs
* Data Generation
* Running the Program

## Imports
The imports section at the beginning of the code serves to add any additional packages or libraries that would be needed in calculations or outputs of the program. These imports include:
* [OS](https://docs.python.org/3/library/os.html) to interact with the operating system to create the folder structure to store our outputs.
* [Math](https://docs.python.org/3/library/math.html) for mathematical operations.
* [Random](https://docs.python.org/3/library/random.html) for random number generation.
* [Numpy](https://numpy.org/) a scientific computing package for math.
* [Pandas](https://pandas.pydata.org/) a data analysis library.

## File Structure
This simply defines in the program where to create output folders to store any generated outputs of the program.

## Variables And Parameters
This section includes any variables or parameters needed throughout the system (also referred to as globally). Here we define what unit sizes we are generating demand for as well as the states of conflict. We also define the global constant for the size of the MEF. This is due to the Planner's Manual using the MEF as the default size for their demand calculations. The size of the MEF here is guessed, and can be easily changed.

## Data Definition
This defines our unit that demand will be generated for. Each unit has a type (platoon, company, MLR, etc), state (competition, crisis, etc), an inflation factor, and an attrition size. The size of each element is also adjustable. For each state of conflict, there is a corresponding attrition size and inflation factor. In a competition state, there is no attrition and no inflation consideration. In a crisis state, demand increases 1.5x, which can be changed. Attrition in crisis is randomly selected between the values 0.01 and 0.1 which is multiplied by the number of people in the unit to decide the final attrition number. In conflict, demand increases 2x, and attrition decided by random selection of a value between 0.1 and 0.4 and multiplying it by the unit size to calculate final attrition. The current values for inflation and attrition factors were selected as they seemed a decent representation for inflation and attrition in a Pacific-based conflict.

Each class of demand has a base unit, which is the MEF daily demand from the Planner's Reference Manual. This is then divided to get the equivalent request per person, followed by the average request. Average request is based on this request per person, taking into account attrition size and any possible inflation factor. Demand is then randomly selected from a normal distribution of this average and a standard deviation of one. All demand is the absolute value of the random selection as negative demand is not possible in this scenario, and a lognormal distribution was not appropriate for the data. All demand was rounded to the nearest two decimal points.

Supply classes seven and eight have not been included due to lack of data reported in the Planner's Reference Manual. 

## Data Tracking
This section contains the mechanisms for tracking and adding data to a DataFrame for later conversion into CSVs.

## Outputs
This section performs the grouping and outputting of the data into CSV format. All data is outputted, as well as data by class of supply, unit size, and conflict state.

## Data Generation
This section has the program generate demand for every unit size and state of conflict previously listed in the global variables.

## Running the Program
Lastly, program is ran. Data is outputted to an "outputs" folder, which contains CSV files of all collected and grouped data.

Examples of the data outputs are below.

### All Data
<img width="1411" alt="all_data" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/dabd3a13-2dcd-499c-9eca-e48ac78b8216">

### By Class of Supply
<img width="755" alt="class_one_data" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/38b9937e-d437-49fc-8edc-78e5d0e2d252">

<img width="631" alt="class_two" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/7c207854-7523-4a6f-a9f2-4bba40b3b1bb">

<img width="625" alt="class_three" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/5f98ced8-0523-4837-a2ed-dc2fb404f0cd">

<img width="636" alt="class_four" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/61d73e53-92e8-4f57-afb9-ebfc3f86ac0f">

<img width="621" alt="class_five" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/81334532-3531-4293-9c78-04eebc2b30cd">

<img width="613" alt="class_six" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/442d45b9-f2a8-4fd2-9908-ade8512d821c">

<img width="624" alt="class_nine" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/ba330cdc-995e-4836-a7b2-1b515759c5d7">

### By Unit Size
<img width="1060" alt="platoon" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/759738a3-2a19-4d83-a9b8-c874cc0aa2dd">

<img width="1205" alt="Company" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/8ebac9be-91c0-470a-8d80-26c61852bd47">

<img width="1330" alt="mlr" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/92f8b076-9dc2-43a3-8ac6-02944fd5b0a7">

<img width="1129" alt="MEF" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/72e38931-bcf8-4286-a9d8-e215fcc6c336">

### By State
<img width="1402" alt="Competition" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/f83c2041-0f1f-4243-90a0-b333304c0b9c">

<img width="1194" alt="Crisis" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/35a421f9-68f7-4147-9304-56a0c3082450">

<img width="1407" alt="conflict" src="https://github.com/itsalljokay/UnitDemandGenerator/assets/97244213/eb688dce-85ae-4410-bb63-ede20c912dcd">











