## mass calculation
                  1.mass of castor wheel=0.018kg
                  2.mass of motor=0.3kg
                  3.Density of acrylic sheet=1.19g/cm^3
                  4.mass of external load=0.3kg
                  5.coefficient of friction=0.4
                  6.volume of face=4/3*pi*r^3
                                  =4/3*3.14*8^3mm
                                  =964.608mm^3
                                  =96.4608cm^3
                  7.mass of the face=volume of face*density of acrylic sheet
                                    =292.92cm^3*1.19g/cm^3
                                    =348.57g
                                    =0.34857kg
                  8.volume of the neck=l*b*h
                                  =18mm*8mm*5mm
                                  =720mm^3
                                  =72cm^3
                  9.mass of the neck=volume of neck*density of acrylic sheet
                                    =72cm^3*1.19g/cm^3
                                    =85.68g
                                    =0.08568kg
                  10.volume of the display=l*b*h
                                          =22mm*8mm*8mm
                                          =1408mm^3
                                          =140.8cm^3
                  11.mass of the display=volume of display*density of acrylic sheet
                                        =140.8cm^3*1.19g/cm^3
                                        = 167.552g
                                        =0.167552kg
                  12.volume of the body=l*b*h
                                       =18mm*10mm*12mm
                                       =2160mm^3
                                       =216cm^3
                  13.mass of the body=volume of the body*density of acrylic sheet
                                     =216cm^3*1.19g/cm^3
                                     =257.04g
                                     =0.257kg
                  14.volume of the base=l*b*h
                                       =18mm*5mm*5mm
                                       =450mm^3
                                       =45cm^3
                  15.mass of the base=volume of the base*density of acrylic sheet
                                     =45cm^3*1.19g/cm^3
                                     =53.55g
                                     =0.0535kg
                   16.volume of the semi circle on base1=1/2*pi*r^2
                                                       =1/2*3.14*2^2mm
                                                       =1/2*3.14*4
                                                       =6.28mm^3
                                                       =0.628cm^3
                  17.mass of the semi circle on base1=volume of the semi circle on base1*density of acrylic sheet
                                                     =0.628cm^3*1.19g/cm^3
                                                     =0.747g
                                                     =0.000747kg
                  18.volume of the base1 rectangulr=l*b*h
                                                   =18mm*6mm*10mm
                                                   =1080mm^3
                                                   =108cm^3
                  19.mass of the base1 rectangular=volume of the base1*density of acrylic sheet
                                                  =108cm^3*1.19g/cm^3
                                                  =128.52g
                                                  =0.12852kg   
                  20.mass of the base1=mass of the base1 rectangular-mass of semi circle on base1         
                                      =0.12852-0.000747
                                      =0.127773kg
                  21.volume of the wheel=pi*r^2
                                    =3.14*3.5^2mm
                                    =38.465mm^3
                                    =3.8465cm^3
                  22.mass of wheel=volume of the wheel*density of acrylic sheet
                                  =3.8465cm^3*1.19g/cm^3
                                  =4.577g
                                  =0.00457kg
## Total load
                  total load=4*Mw+2*Mm+MEl+Mf+Mn+Md+MB+Mb+Mb1
                            =4*0.00457+2*0.3+0.3+0.114+0.08568+0.1675+0.257+0.0535+0.127773
                            =1.723733kg
## Load on each motor
                  =total/2
                  =1.723733/2
                  =0.861kg
## Force calculation
                  F=0.4*total load*g
                   =0.4*0.861kg*9.8
                   =3.37kgcm
## Torque calculation
                 T=force*radius*1.5
                  =3.37kgcm*3.5*10^-2*1.5
                  =17.6925*10^-2
                  =0.176925/0.098 
                  =1.80kgcm
so we decide to use a 150 RPM motor
## Power calculation
                DC Motor=12V
                Arudino=5V
## For 12V Adapter 
                current for DC motor=150mA*No of DC motor
                                    =150mA*2
                                    =300mA
## For 5V Adapter
                current for aurdino=400*1.5
                                   =600mA
                power=12V*2A+5V*1A
                     =24+5
                     =29watt

                  
                                      
                                      
                                      
                  