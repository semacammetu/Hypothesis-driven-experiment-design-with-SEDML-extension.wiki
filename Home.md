Welcome to the Hypothesis-driven-experiment-design-with-SEDML-extension wiki!

Hospital bed availability became one of the major concerns in many countries during the COVID-19 pandemic. Discovering the conditions causing this fatal problem, at least in An-kara, before it aggravates is the concern of this case study. Thus, we formulated our concern based on the previously established steps of the scientific process in the Introduction section, with an appropriate question addressing the problem and hypotheses targeting to solve the problem. Specifically, the formalized questions as ptSTL formulas describe the hypotheses.
The Hospital Bed Availability study is modeled based on the hospitals in the capital city of Turkey, Ankara dedicated to serving the COVID-19 patients. There exist 6 hospitals and these hospitals are intentionally selected as they serve the most of the patients in Ankara. Authorities state that depending on the daily situation and their capacity, the hospitals transfer patients to the closest hospitals. For example, if the Bilkent Sehir Hastanesi gets filled up, the closest hospitals Ankara Gazi Universitesi Hastanesi and Sehit Sait Erturk Devlet Hastanesi will start to admit more patients than average, depending on the increase of daily COVID-19 patients. Thus, keeping the accurate number of occupancy and predicting the possible increase in the number of patients becomes quite important for the healthcare professionals.
As we propose to study predictive analysis on hospital bed availability, we stipulated two main required data: first is the bed capacity of each hospital, second is the daily number of hospitalized COVID-19 patients in Turkey. However, as of being the capital city of Turkey and its location, hospitals in Ankara also admit patients from other cities due to its hospital capacity. Therefore, a third parameter for the number of COVID-19 patients from neighbor cities are added to the study. Additionally, a state vector retains the number of daily bed occupancy of each hospital \textbf{i}, the number of daily COVID-19 patients \textbf{j}, and the daily number of admitted COVID-19 patients from the neighbor cities \textbf{k} at a certain state. We denote the daily number of bed occupancy \textbf{$h^{i}$} on each hospital \textbf{i}. 

The capacity of the hospitals is given in Table \ref{hospitalcapacity}. The capacity of the hospitals is 117, 3810, 300, 1150, 115, and 480, respectively. Considering the capacity of the \textit{Bilkent Sehir Hastanesi}, the hospital becomes the major center where it should raise an alert in case of fullness. Finally, a hospital is considered to be over capacity by having many patients over 80\% of the capacity.


\begin{table}[]
\centering
\begin{tabular}{|l|l|l|}
\hline
\textbf{Number}               &\textbf{Hospital Name}               & \textbf{Bed Capacity} \\ \hline
h0 & Ankara Gazi Universitesi Hastanesi   & 117 \\ \hline
h1 & Bilkent Sehir Hastanesi               & 3810   \\ \hline
h2  & Diskapi Yildirim Beyazit Egitim ve Arastirma Hastanesi            & 300  \\ \hline
h3 & Gulhane education and research hospital & 1150  \\ \hline
h4  & Sehit Sait Erturk Devlet Hastanesi  & 115  \\ \hline
h5  & Yeni Sincan Devlet Hastanesi  & 480  \\ \hline
\end{tabular}
\caption{Selected hospitals with COVID-19 services in Ankara and their capacities \citep{TTB2019}}
\label{hospitalcapacity}
\end{table}