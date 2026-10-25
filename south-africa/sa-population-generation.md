# Population generation


The Java code referenced on this page is in the public domain, and currently (June 2014) resides in the MATSim playground <code>southafrica</code>. 
As with all MATSim code, it is released under the <a href="http://www.gnu.org/licenses/gpl-2.0.html">GNU General Public License</a> 
as published by the Free Software Foundation. 
Refer to the <a href="http://www.matsim.org/">MATSim website</a> on how to get the code. 


## Multi-level iterative proportional fitting

The Census data in South Africa is quite rich. 
On the one hand we have the aggregate <a href="https://www.statssa.gov.za/Census2011/Products.asp">Community Profile</a> data, 
which is aggregated to a certain zonal level. 
You might know how many people in a subplace fall within a certain age group; 
how many males and females there are in the subplace; 
or how many households there are living in informal backyard dwellings. 
But the data remains aggregate at the subplace level. 
You do not know if a particular person, say Joe, is a working Black African man, aged 35, in a household with 6 members. 
And this is the level of detail we need for a MATSim population.

To bridge this gap, a second source of data is also released by Statistics South Africa, namely the 10% Public Use Sample. 
This includes the detailed records of 10% of the population, accounting for both households and its members. 
One can also also obtain this micro data from Minnesota Population Centre (2013) through their <a href="https://international.ipums.org/international/citation.shtml">Integrated Public Use Microdata Series</a>. 
The latest Census 2011 sample was not available online yet at the time of releasing this information (June 2014). 
Each record in this sample reveals all the details of an individual person captured during census. 
The records are sampled in such a way that all members of a household are included. 
The catch, due to privacy, is that the geographic level of detail is much coarser than the subplace tables of the Community Profile.

The process of Multi-Level Iterative Proportional Fitting (MLIPF) is applied "to combine census microdata (the reference sample) with 
aggregate data at various levels in order to generate a set of agents for which 
(a) the distribution and correlation of the agents’ attributes are similar to those in the census microsample, and 
(b) the number of agents within each category matches the aggregate data" (Müller & Axhausen, 2012). 
Here we've relied on the implementation of Kirill Müller that is available in the 
<a href="https://github.com/krlmlr/MultiLevelIPF">public domain</a>, and also Pieter Fourie's patient explanation. 
The multi-level aspect ensures that we can generate a population that is simultaneously accurate at household level, 
and at individual level.

### Preparing the data

#### Control totals

For each study area we extract two tables from the Community Profile data. 
The first is taken from the <em>Dwellings</em> database at subplace level and is used as control totals for households. 
Each row represents a subplace, and the columns/fields represent household income class codes. 
For example, here are the household control totals for the first two subplaces of Gauteng.

<table>
	<tbody>
		<tr>
			<th><pre>SP_CODE</pre></th>
			<th><pre>i1</pre></th>
			<th><pre>i2</pre></th>
			<th><pre>i3</pre></th>
			<th><pre>i4</pre></th>
			<th><pre>i5</pre></th>
			<th><pre>i6</pre></th>
			<th><pre>i7</pre></th>
			<th><pre>i8</pre></th>
			<th><pre>i9</pre></th>
			<th><pre>i10</pre></th>
			<th><pre>i11</pre></th>
			<th><pre>i12</pre></th>
		</tr>
		<tr>
			<td><pre>760001001</pre></td>
			<td><pre>717</pre></td>
			<td><pre>256</pre></td>
			<td><pre>336</pre></td>
			<td><pre>554</pre></td>
			<td><pre>764</pre></td>
			<td><pre>880</pre></td>
			<td><pre>741</pre></td>
			<td><pre>409</pre></td>
			<td><pre>92</pre></td>
			<td><pre>9</pre></td>
			<td><pre>2</pre></td>
			<td><pre>6</pre></td>
		</tr>
		<tr>
			<td><pre>760002001</pre></td>
			<td><pre>472</pre></td>
			<td><pre>164</pre></td>
			<td><pre>279</pre></td>
			<td><pre>485</pre></td>
			<td><pre>669</pre></td>
			<td><pre>559</pre></td>
			<td><pre>373</pre></td>
			<td><pre>145</pre></td>
			<td><pre>28</pre></td>
			<td><pre>3</pre></td>
			<td><pre>1</pre></td>
			<td><pre>3</pre></td>
		</tr>
		<tr>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
			<td><pre>...</pre></td>
		</tr>
	</tbody>
</table>

We see that there is a total of 4766 households (row sum) in subplace 760001001, 
which is <a href="http://osm.org/go/k06x4E7k-?layers=C">Stretford</a> in the Orange Farm township of Sedibeng, South of Johannesburg. 
For the individuals we use race and gender as control totals, and this data was taken from the <em>Family</em> database 
of the Community Profile. 
Again, using Gauteng as an example, here are the individual control totals first two subplaces.

<table>
	<tbody>
		<tr>
			<th><pre>SP_CODE</pre></th>
			<th><pre>d11</pre></th>
			<th><pre>d21</pre></th>
			<th><pre>d31</pre></th>
			<th><pre>d41</pre></th>
			<th><pre>d12</pre></th>
			<th><pre>d22</pre></th>
			<th><pre>d32</pre></th>
			<th><pre>d42</pre></th>
		</tr>
		<tr>
			<td><pre>760001001</pre></td>
			<td><pre>8254</pre></td>
			<td><pre>44</pre></td>
			<td><pre>8</pre></td>
			<td><pre>4</pre></td>
			<td><pre>9025</pre></td>
			<td><pre>40</pre></td>
			<td><pre>3</pre></td>
			<td><pre>3</pre></td>
		</tr>
		<tr>
			<td><pre>760002001</pre></td>
			<td><pre>5924</pre></td>
			<td><pre>8</pre></td>
			<td><pre>3</pre></td>
			<td><pre>4</pre></td>
			<td><pre>6413</pre></td>
			<td><pre>18</pre></td>
			<td><pre>0</pre></td>
			<td><pre>6</pre></td>
		</tr>
		<tr>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
		</tr>
	</tbody>
</table>

Here we see that there are 17,381 individuals in the Stretford subplace, giving us an average of 3.65 persons per household. 
The demographic codes used is made up of two digits. 
The first represents the population group: <em>Black African</em> (1); <em>Coloured</em> (2); <em>Indian/Asian</em> (3) and <em>White</em> (4). 
The second is gender: <em>Male</em> (1) and <em>Female</em> (2). 
The two tables were then joined to form a single table that contained both household and individual control totals. 

#### Reference sample

Initially we started by parsing the complete 10% sample into a MATSim population, using the class <code>playground.southafrica.population.census2011.Census2011SampleParser</code>. 
Then, for each of the study areas, we extracted those records that fell within the district of the study area. 
For this we used the class <code>playground.southafrica.population.census2011.DistrictPopulationExtractor2011</code> in MATSim. 
Finally, the population was written to tab-delimited text file using <code>playground.southafrica.population.census2011.IpfWriter2011</code>. 
The code of those classes are all well-documented, and the interested reader may find more detail in the code if required. 
Here is and excerpt of the first few records of the reference sample for eThekwini:

<table>
	<tbody>
		<tr>
			<th><pre>HHNR</pre></th>
			<th><pre>PNR</pre></th>
			<th><pre>HHS</pre></th>
			<th><pre>HT</pre></th>
			<th><pre>MDT</pre></th>
			<th><pre>POP</pre></th>
			<th><pre>INC</pre></th>
			<th><pre>PNRHH</pre></th>
			<th><pre>AGE</pre></th>
			<th><pre>GEN</pre></th>
			<th><pre>REL</pre></th>
			<th><pre>EMPL</pre></th>
			<th><pre>SCH</pre></th>
		</tr>
		<tr>
			<td><pre>100335475170</pre></td>
			<td><pre>1</pre></td>
			<td><pre>3</pre></td>
			<td><pre>1</pre></td>
			<td><pre>2</pre></td>
			<td><pre>4</pre></td>
			<td><pre>8</pre></td>
			<td><pre>1</pre></td>
			<td><pre>57</pre></td>
			<td><pre>1</pre></td>
			<td><pre>1</pre></td>
			<td><pre>1</pre></td>
			<td><pre>0</pre></td>
		</tr>
		<tr>
			<td><pre>100335475170</pre></td>
			<td><pre>2</pre></td>
			<td><pre>3</pre></td>
			<td><pre>1</pre></td>
			<td><pre>2</pre></td>
			<td><pre>4</pre></td>
			<td><pre>8</pre></td>
			<td><pre>2</pre></td>
			<td><pre>52</pre></td>
			<td><pre>2</pre></td>
			<td><pre>2</pre></td>
			<td><pre>0</pre></td>
			<td><pre>0</pre></td>
		</tr>
		<tr>
			<td><pre>100335475170</pre></td>
			<td><pre>3</pre></td>
			<td><pre>3</pre></td>
			<td><pre>1</pre></td>
			<td><pre>2</pre></td>
			<td><pre>4</pre></td>
			<td><pre>8</pre></td>
			<td><pre>3</pre></td>
			<td><pre>23</pre></td>
			<td><pre>1</pre></td>
			<td><pre>4</pre></td>
			<td><pre>1</pre></td>
			<td><pre>0</pre></td>
		</tr>
		<tr>
			<td><pre>100335475267</pre></td>
			<td><pre>4</pre></td>
			<td><pre>2</pre></td>
			<td><pre>1</pre></td>
			<td><pre>1</pre></td>
			<td><pre>4</pre></td>
			<td><pre>8</pre></td>
			<td><pre>1</pre></td>
			<td><pre>67</pre></td>
			<td><pre>1</pre></td>
			<td><pre>1</pre></td>
			<td><pre>0</pre></td>
			<td><pre>0</pre></td>
		</tr>
		<tr>
			<td><pre>100335475267</pre></td>
			<td><pre>5</pre></td>
			<td><pre>2</pre></td>
			<td><pre>1</pre></td>
			<td><pre>1</pre></td>
			<td><pre>4</pre></td>
			<td><pre>8</pre></td>
			<td><pre>2</pre></td>
			<td><pre>61</pre></td>
			<td><pre>2</pre></td>
			<td><pre>2</pre></td>
			<td><pre>1</pre></td>
			<td><pre>0</pre></td>
		</tr>
		<tr>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
			<td colspan="1"><pre>...</pre></td>
		</tr>
	</tbody>
</table>

Here we see the records of two households. 
The field <code>HHNR</code> represents the household's unique number; 
<code>PNR</code> is the unique person number; 
<code>HHS</code> is the number of household members; 
<code>HT</code> and <code>MDT</code> are the housing and main dwelling type, respectively; 
<code>POP</code> is the population group of the individual; 
<code>INC</code> is the income class for the household; 
<code>PNRHH</code> is the individual's person number within the household; 
<code>AGE</code> is the individual's age; 
<code>GENDER</code> the individual's gender (<code>1</code> represents male, and <code>2</code> represents female); 
<code>REL</code> is the individual's role in the household; 
<code>EMPL</code> is the current employment status; 
and <code>SCH</code> the current level of school being attended. 


<b>Estimating weights and sampling a population</b>


The entropy-maximisation algorithm of Kirill Müller's <a href="https://github.com/krlmlr/MultiLevelIPF">MLIPF implementation</a> was used. 
The implementation is in <a href="http://www.r-project.org">R</a> (R Core Team, 2014), 
and we provide the multi-thread script we use [RunMultiIPF.R](south-africa/RunMultiIPF.R), 
with the associated <code>config.xml</code> file provided ([config.xml](south-africa/config.xml)). 
The script can/should be run from the command line as it takes four arguments, and in this order:

<ol>
	<li>the <em>working directory</em> where the script will find a folder named <code>./data2010/</code> in which the control totals and reference samples for the specific area is found;</li>
	<li>the <em>area</em> name on which to execute the MLIPF;</li>
	<li>the <em>number of cores</em> to use. The script was implemented making use of parallelisation since this is a fairly computationally burdensome exercise; and</li>
	<li>a boolean argument indicating if only the first zone should be estimated (<code>TRUE</code>), or all of the zones in the control totals file (<code>FALSE</code>) . This was just for debugging purposes, but you might find it useful to just play around.</li>
</ol>

The output is a folder containing two files per zone, one containing the final weights for each record in the reference sample, 
and a simulated population from the reference sample using those weights. 
We retained the weights since one may wish to generate multiple populations for evaluation purposes in future. 
A single, three-column file is also written out. 
The first field shows the subplace code, the second field indicates whether the entropy-maximisation converged successfully or not, 
and the third field provides the final/best residual.

## Building the population

Each area is made up of two subpopulations: persons (households and its members), and commercial vehicles.

### Households and persons

We used the output from the MLIPF R-script as core input to generate a MATSim population from the sampled persons. 
The class <code>playground.southafrica.population.census2011.PopulationBuilder2011</code> requires four arguments, and in this order:

<ol>
	<li>the path to the folder containing the output from the MLIPF script;</li>
	<li>the path to the subplace shapefile (these shapefiles are also distributed as part of the Community Profile product);</li>
	<li>the field index of the shapefile containing the subplace code; and</li>
	<li>the path to the output folder where the 100% sample is written to.</li>
</ol>

The above class creates and writes four files. 
The first is <code>household.xml.gz</code>, a file containing for each household a unique Id, 
the unique Id of each household member, and the annual income of the household. 
Here is an example of two households in the City of Cape Town.

<pre>
<code>
   &lt;household id=&quot;4&quot;&gt;
      &lt;members&gt;
         &lt;personId refId=&quot;15&quot;/&gt;
         &lt;personId refId=&quot;16&quot;/&gt;
         &lt;personId refId=&quot;17&quot;/&gt;
         &lt;personId refId=&quot;18&quot;/&gt;
         &lt;personId refId=&quot;19&quot;/&gt;
      &lt;/members&gt;
      &lt;income currency=&quot;ZAR&quot; period=&quot;year&quot;&gt;
         38400.0
      &lt;/income&gt;
   &lt;/household&gt;
   &lt;household id=&quot;5&quot;&gt;
      &lt;members&gt;
         &lt;personId refId=&quot;20&quot;/&gt;
         &lt;personId refId=&quot;21&quot;/&gt;
         &lt;personId refId=&quot;22&quot;/&gt;
      &lt;/members&gt;
      &lt;income currency=&quot;ZAR&quot; period=&quot;year&quot;&gt;
         153600.0
      &lt;/income&gt;
   &lt;/household&gt;
</code>
</pre>

Here we see two households. 
The first, household 4, has five members and an annual income of R 38,400 per annum. 
The second, household 5, has three members and an annual income of R153,600. 
The second file is <code>householdAttributes.xml.gz</code> which contains three additional attributes for each household, 
namely the housing and main dwelling type as specified in the Census 2011 data, as well as the household's home coordinate. 
The building type has particular reference in the South African context given the prevalent economic inequality. 
Here is an example for the two households mentioned above.

<pre>
<code>
   &lt;object id=&quot;4&quot;&gt;
      &lt;attribute name=&quot;homeCoord&quot; class=&quot;org.matsim.core.utils.geometry.CoordImpl&quot;&gt;(-497194.98;-3725230.62)&lt;/attribute&gt;
      &lt;attribute name=&quot;housingType&quot; class=&quot;java.lang.String&quot;&gt;House&lt;/attribute&gt;
      &lt;attribute name=&quot;mainDwellingType&quot; class=&quot;java.lang.String&quot;&gt;SemiDetachedHouse&lt;/attribute&gt;
   &lt;/object&gt;
   &lt;object id=&quot;5&quot;&gt;
      &lt;attribute name=&quot;homeCoord&quot; class=&quot;org.matsim.core.utils.geometry.CoordImpl&quot;&gt;(-496950.18;-3726413.24)&lt;/attribute&gt;
      &lt;attribute name=&quot;housingType&quot; class=&quot;java.lang.String&quot;&gt;House&lt;/attribute&gt;
      &lt;attribute name=&quot;mainDwellingType&quot; class=&quot;java.lang.String&quot;&gt;Apartment&lt;/attribute&gt;
   &lt;/object&gt;
</code></pre>

The first household with its 5 members lives in a semi-detached house, while the second with its 3 members lives in an apartment. 
Going into more detail, the next file is <code>population.xml.gz</code> and looks at each individual, 
providing the person's unique Id as well as its age, gender and employment status. 
Each person has a plan that contains a single home activity, and if all went well with our code, they should share the same location. 
Here is an example of the first household given above.

<pre>
<code>
   &lt;person id=&quot;15&quot; sex=&quot;m&quot; age=&quot;39&quot; employed=&quot;no&quot;&gt;
      &lt;plan selected=&quot;yes&quot;&gt;
         &lt;act type=&quot;home&quot; x=&quot;-497194.9773584504&quot; y=&quot;-3725230.624663724&quot; /&gt;
      &lt;/plan&gt;
   &lt;/person&gt;
   &lt;person id=&quot;16&quot; sex=&quot;f&quot; age=&quot;35&quot; employed=&quot;yes&quot;&gt;
      &lt;plan selected=&quot;yes&quot;&gt;
         &lt;act type=&quot;home&quot; x=&quot;-497194.9773584504&quot; y=&quot;-3725230.624663724&quot; /&gt;
      &lt;/plan&gt;
   &lt;/person&gt;
   &lt;person id=&quot;17&quot; sex=&quot;m&quot; age=&quot;17&quot; employed=&quot;no&quot;&gt;
      &lt;plan selected=&quot;yes&quot;&gt;
         &lt;act type=&quot;home&quot; x=&quot;-497194.9773584504&quot; y=&quot;-3725230.624663724&quot; /&gt;
      &lt;/plan&gt;
   &lt;/person&gt;
   &lt;person id=&quot;18&quot; sex=&quot;f&quot; age=&quot;6&quot; employed=&quot;no&quot;&gt;
      &lt;plan selected=&quot;yes&quot;&gt;
         &lt;act type=&quot;home&quot; x=&quot;-497194.9773584504&quot; y=&quot;-3725230.624663724&quot; /&gt;
      &lt;/plan&gt;
   &lt;/person&gt;
   &lt;person id=&quot;19&quot; sex=&quot;m&quot; age=&quot;4&quot; employed=&quot;no&quot;&gt;
      &lt;plan selected=&quot;yes&quot;&gt;
      &lt;act type=&quot;home&quot; x=&quot;-497194.9773584504&quot; y=&quot;-3725230.624663724&quot; /&gt;
      &lt;/plan&gt;
   &lt;/person&gt;
</code>
</pre>

The family of five includes an unemployed father of 39, an employed mother of 35 and their three children: 
a boy aged 17, a girl aged 6, and a boy aged 4. 
The final file, <code>personAttributes.xml.gz</code>, contains additional attributes for each individual, namely


<pre>
<code>
   &lt;object id=&quot;15&quot;&gt;
      &lt;attribute name=&quot;age&quot; class=&quot;java.lang.Integer&quot;&gt;39&lt;/attribute&gt;
      &lt;attribute name=&quot;gender&quot; class=&quot;java.lang.String&quot;&gt;Male&lt;/attribute&gt;
      &lt;attribute name=&quot;householdId&quot; class=&quot;java.lang.String&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;population&quot; class=&quot;java.lang.String&quot;&gt;Coloured&lt;/attribute&gt;
      &lt;attribute name=&quot;relationship&quot; class=&quot;java.lang.String&quot;&gt;Head&lt;/attribute&gt;
      &lt;attribute name=&quot;school&quot; class=&quot;java.lang.String&quot;&gt;None&lt;/attribute&gt;
   &lt;/object&gt;
   &lt;object id=&quot;16&quot;&gt;
      &lt;attribute name=&quot;age&quot; class=&quot;java.lang.Integer&quot;&gt;35&lt;/attribute&gt;
      &lt;attribute name=&quot;gender&quot; class=&quot;java.lang.String&quot;&gt;Female&lt;/attribute&gt;
      &lt;attribute name=&quot;householdId&quot; class=&quot;java.lang.String&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;population&quot; class=&quot;java.lang.String&quot;&gt;Coloured&lt;/attribute&gt;
      &lt;attribute name=&quot;relationship&quot; class=&quot;java.lang.String&quot;&gt;Partner&lt;/attribute&gt;
      &lt;attribute name=&quot;school&quot; class=&quot;java.lang.String&quot;&gt;None&lt;/attribute&gt;
   &lt;/object&gt;
   &lt;object id=&quot;17&quot;&gt;
      &lt;attribute name=&quot;age&quot; class=&quot;java.lang.Integer&quot;&gt;17&lt;/attribute&gt;
      &lt;attribute name=&quot;gender&quot; class=&quot;java.lang.String&quot;&gt;Male&lt;/attribute&gt;
      &lt;attribute name=&quot;householdId&quot; class=&quot;java.lang.String&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;population&quot; class=&quot;java.lang.String&quot;&gt;Coloured&lt;/attribute&gt;
      &lt;attribute name=&quot;relationship&quot; class=&quot;java.lang.String&quot;&gt;Child&lt;/attribute&gt;
      &lt;attribute name=&quot;school&quot; class=&quot;java.lang.String&quot;&gt;School&lt;/attribute&gt;
   &lt;/object&gt;
   &lt;object id=&quot;18&quot;&gt;
      &lt;attribute name=&quot;age&quot; class=&quot;java.lang.Integer&quot;&gt;6&lt;/attribute&gt;
      &lt;attribute name=&quot;gender&quot; class=&quot;java.lang.String&quot;&gt;Female&lt;/attribute&gt;
      &lt;attribute name=&quot;householdId&quot; class=&quot;java.lang.String&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;population&quot; class=&quot;java.lang.String&quot;&gt;Coloured&lt;/attribute&gt;
      &lt;attribute name=&quot;relationship&quot; class=&quot;java.lang.String&quot;&gt;Child&lt;/attribute&gt;
      &lt;attribute name=&quot;school&quot; class=&quot;java.lang.String&quot;&gt;School&lt;/attribute&gt;
   &lt;/object&gt;
   &lt;object id=&quot;19&quot;&gt;
      &lt;attribute name=&quot;age&quot; class=&quot;java.lang.Integer&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;gender&quot; class=&quot;java.lang.String&quot;&gt;Male&lt;/attribute&gt;
      &lt;attribute name=&quot;householdId&quot; class=&quot;java.lang.String&quot;&gt;4&lt;/attribute&gt;
      &lt;attribute name=&quot;population&quot; class=&quot;java.lang.String&quot;&gt;Coloured&lt;/attribute&gt;
      &lt;attribute name=&quot;relationship&quot; class=&quot;java.lang.String&quot;&gt;Child&lt;/attribute&gt;
      &lt;attribute name=&quot;school&quot; class=&quot;java.lang.String&quot;&gt;NotApplicable&lt;/attribute&gt;
   &lt;/object&gt;
</code>
</pre>

These richly described population files are quite sizeable, 
so we provided 10% samples for each area [here](sa-population-files). 
To ensure that the sampling retains the household structure, we executed the sampling using the class <code>playground.southafrica.population.HouseholdSampler</code>. 

### Freight

The second subpopulation provided was not originally within the scope of the Treasury project, but we thought it appropriate to add it anyway. 
To understand the activity chains (plans) of commercial vehicles, we studied the detailed GPS records of more than 40,000 commercial vehicles, 
courtesy of <a href="http://www.ctrack.com">Digicore's Ctrack</a> vehicle tracking and fleet management product offering. 
The details of the study was published by Joubert & Axhausen (2011). 
Subsequently, the activity chains were used to generate a path-dependent complex network, of which an early version was written up in Joubert and Axhausen (2013). 
Using specific density-based clustering parameters (radius of 30 metres and a minimum number of points, p<sub>min</sub>, of 15), 
we generated a national population of commercial vehicles that accounts for 10% of all registered commercial vehicles in South Africa. 
A brief video of the resulting population sample is available on <a href="https://www.youtube.com/watch?v=o60A4r6sSsE">YouTube</a>. 
Here is a static view showing the national extent and intensity of commercial vehicle activities in South Africa.

<img width="500" src="south-africa/NationalFreight.png">

For each of the nine study areas, we limited the freight subpopulation to those vehicles that conduct at least one activity inside the envelope of the study area.


## References:

- Joubert, J.W., Axhausen, K.W. (2011). Inferring commercial vehicle activities in Gauteng, South Africa. <a>Journal of Transport Geography</a>, 19(1), 115-124.

- Joubert, J.W., Axhausen, K.W. (2013). A complex network approach to understand commercial vehicle movement. <a href="http://link.springer.com/article/10.1007%2Fs11116-012-9439-0">Transportation</a>, 40 (3), 729–750. 

- Minnesota Population Centre (2013). Integrated Public Use Microdata Series, International: Version 6.2 (Machine-readable database). Minneapolis, University of Minnesota.

- Müller, K., Axhausen, K.W. (2012). Multi-level fitting algorithms for population synthesis, <a href="http://www.ivt.ethz.ch/vpl/publications/reports"><em>Working paper</em>, <strong>821</strong></a>, Institute for Transport Planning and Systems (IVT), ETH Zurich, Switzerland.

- R Core Team (2014). R: A language and environment for statistical computing. R Foundation for Statistical Computing, Vienna, Austria.

