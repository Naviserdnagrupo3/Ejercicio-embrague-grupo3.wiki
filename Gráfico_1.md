#datos
a = 1568/3175 
b = 84.1348-105.01
#análisis
thII=np.arange((20*np.pi)/3,50*np.pi,1) #creando lista numérica
vthII = np.array(np.deg2rad(thII)) #transformado a una matriz
vsII= ((a*(vthII**2))-b)

thI=np.arange((10*np.pi)/3,(20*np.pi)/3,1) #creando lista numérica
vthI = np.array(np.deg2rad(thI)) #transformado a una matriz
vsI= (((a*(vthI**2))-b))*0

#plot velocidades
fig=go.Figure()

fig.add_trace(go.Scatter(x=thI, y=vsI, 
                         mode='lines', 
                         name='Torque 100-200'))
fig.add_trace(go.Scatter(x=thII, y=vsII, 
                         mode='lines', 
                         name='Torque 200-1500'))
 
fig.update_layout(title='Torque en funcion de la velocidad angular',
                   xaxis_title='Velocidad angular [rad/s]',
                   yaxis_title='Torque [Nm]')
fig.show()