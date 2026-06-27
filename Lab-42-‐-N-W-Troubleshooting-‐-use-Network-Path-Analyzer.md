- OCI Network Path Analyzer (NPA) is a diagnostic and reachability validation tool that simulates point-to-point network traffic to find connectivity or security misconfigurations. Like the Network Visualizer, it is part of the [Network Command Center] and is provided at no extra cost.

Crucially, NPA does not send actual data packets across your network. Instead, it uses an open-source network simulation engine called Batfish to mathematically analyze your live cloud configuration rules and determine if traffic can successfully flow.

## Steps to use Network Path Analyzer

1. Go to networking >> Network path analyzer >> Create path analysis

<img width="805" height="441" alt="image" src="https://github.com/user-attachments/assets/13cc076a-08b3-4e2d-bb66-173ef01bdcb5" />


2. click on create path analysis and enter configure details

<img width="1176" height="537" alt="image" src="https://github.com/user-attachments/assets/9b0ded92-0860-494c-966b-fc208b7795fa" />


3. Next, select the source and give all details of bastion server instance

<img width="774" height="493" alt="image" src="https://github.com/user-attachments/assets/04d4f019-4b42-41d1-8152-e9a8e6adf3dd" />

4. Then, enter all details of the destination, which is app server instance

<img width="809" height="542" alt="image" src="https://github.com/user-attachments/assets/0013b68d-a09d-47e6-9922-607f421530af" />

5. As we can path analysis in running

<img width="1157" height="427" alt="image" src="https://github.com/user-attachments/assets/08216a98-c4c0-4518-a1ac-9877747a9257" />


6. Here, analysis has been done and it says that both directions are reachable

<img width="1144" height="295" alt="image" src="https://github.com/user-attachments/assets/6de41c9a-23a2-4700-9a8e-7d9df9ca8402" />


7. Click on 3 dots and select view path analysis result

<img width="1278" height="318" alt="image" src="https://github.com/user-attachments/assets/641ee507-5ce0-40e4-9b9e-5e24d7c60738" />


8. You can see the result

<img width="1176" height="579" alt="image" src="https://github.com/user-attachments/assets/eb95dfcd-9102-4464-898d-4667886817c9" />

.

<img width="1152" height="576" alt="image" src="https://github.com/user-attachments/assets/50c2cdcd-5334-4c1a-a78e-27377b66feae" />


9. click on hop 1 and it will show detailed information

<img width="1127" height="356" alt="image" src="https://github.com/user-attachments/assets/81d056a3-996e-4be5-aa1a-6adf427687e0" />

.

<img width="913" height="472" alt="image" src="https://github.com/user-attachments/assets/10dea69e-50da-4565-9d49-445cc05769bb" />
