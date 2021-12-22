{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 29,
   "metadata": {},
   "outputs": [],
   "source": [
    "import numpy as np #importar libreria matematica\n",
    "import plotly.express as px #herramienta de plot\n",
    "import plotly.graph_objects as go"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "# sistemas de referencia y cinemática\n",
    "\n",
    "## coordenadas rectangulares\n",
    "\n",
    "![title](E-rectP_12-4.png)\n",
    ">  La leva circular de radio $R=16[mm]$ pivota alrededor de O y produce una excentricidad de $\\frac{R}{2}$. Utilziando geometría se puede demostrar que la relación entre $x$, la posición coordenada del punto $A$, y el ángulo $\\theta$ como $$x(\\theta)=\\frac{R}{2}\\Bigg(cos(\\theta)+\\sqrt{cos^2(\\theta)+3}\\Bigg)$$<br>Si la leva rota horario alrededor de O con velocidad angular constante $\\dot{\\theta}=2000[rpm]$ Determinar la velocidad del seguidor. \n",
    "\n",
    "Derivando se tiene: $$v=-\\frac{R}{2}sen(\\theta)\\Bigg(1+\\frac{cos(\\theta)}{\\sqrt{cos^2(\\theta)+3}}\\Bigg)\\dot{\\theta}$$\n",
    "\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 41,
   "metadata": {},
   "outputs": [
    {
     "data": {
      "application/vnd.plotly.v1+json": {
       "config": {
        "plotlyServerURL": "https://plot.ly"
       },
       "data": [
        {
         "hovertemplate": "theta[deg]=%{x}<br>velocidad seguidor[m/s]=%{y}<extra></extra>",
         "legendgroup": "",
         "line": {
          "color": "#636efa",
          "dash": "solid"
         },
         "mode": "lines",
         "name": "",
         "orientation": "v",
         "showlegend": false,
         "type": "scatter",
         "x": [
          0,
          1,
          2,
          3,
          4,
          5,
          6,
          7,
          8,
          9,
          10,
          11,
          12,
          13,
          14,
          15,
          16,
          17,
          18,
          19,
          20,
          21,
          22,
          23,
          24,
          25,
          26,
          27,
          28,
          29,
          30,
          31,
          32,
          33,
          34,
          35,
          36,
          37,
          38,
          39,
          40,
          41,
          42,
          43,
          44,
          45,
          46,
          47,
          48,
          49,
          50,
          51,
          52,
          53,
          54,
          55,
          56,
          57,
          58,
          59,
          60,
          61,
          62,
          63,
          64,
          65,
          66,
          67,
          68,
          69,
          70,
          71,
          72,
          73,
          74,
          75,
          76,
          77,
          78,
          79,
          80,
          81,
          82,
          83,
          84,
          85,
          86,
          87,
          88,
          89,
          90,
          91,
          92,
          93,
          94,
          95,
          96,
          97,
          98,
          99,
          100,
          101,
          102,
          103,
          104,
          105,
          106,
          107,
          108,
          109,
          110,
          111,
          112,
          113,
          114,
          115,
          116,
          117,
          118,
          119,
          120,
          121,
          122,
          123,
          124,
          125,
          126,
          127,
          128,
          129,
          130,
          131,
          132,
          133,
          134,
          135,
          136,
          137,
          138,
          139,
          140,
          141,
          142,
          143,
          144,
          145,
          146,
          147,
          148,
          149,
          150,
          151,
          152,
          153,
          154,
          155,
          156,
          157,
          158,
          159,
          160,
          161,
          162,
          163,
          164,
          165,
          166,
          167,
          168,
          169,
          170,
          171,
          172,
          173,
          174,
          175,
          176,
          177,
          178,
          179
         ],
         "xaxis": "x",
         "y": [
          0,
          -0.043861011260566435,
          -0.08769864096658024,
          -0.13148951545701806,
          -0.17521027687987684,
          -0.2188375911516166,
          -0.26234815598260086,
          -0.30571870899066267,
          -0.34892603592503096,
          -0.3919469790229788,
          -0.4347584455217014,
          -0.477337416348091,
          -0.5196609550092415,
          -0.561706216706688,
          -0.6034504576975545,
          -0.6448710449259286,
          -0.6859454659479292,
          -0.7266513391740272,
          -0.7669664244522462,
          -0.8068686340158893,
          -0.8463360438193748,
          -0.8853469052856456,
          -0.9238796574883898,
          -0.9619129397919767,
          -0.9994256049715683,
          -1.036396732835257,
          -1.072805644369323,
          -1.1086319164267675,
          -1.1438553969781287,
          -1.178456220942215,
          -1.2124148266127832,
          -1.245711972695297,
          -1.2783287559657228,
          -1.310246629560837,
          -1.34144742190668,
          -1.3719133562886066,
          -1.4016270710628156,
          -1.4305716405052658,
          -1.458730596289513,
          -1.486087949580172,
          -1.512628213723454,
          -1.538336427510528,
          -1.5631981789832718,
          -1.5871996297453874,
          -1.6103275397347803,
          -1.6325692924056217,
          -1.6539129202606306,
          -1.674347130665844,
          -1.6938613318715394,
          -1.7124456591541122,
          -1.730091000984605,
          -1.7467890251203273,
          -1.7625322045066998,
          -1.7773138428671753,
          -1.791128099849927,
          -1.8039700155910992,
          -1.8158355345459145,
          -1.8267215284309215,
          -1.8366258181133512,
          -1.8455471942770514,
          -1.8534854366889408,
          -1.86044133188557,
          -1.8664166890963123,
          -1.8714143542181327,
          -1.8754382216569334,
          -1.8784932438523134,
          -1.8805854383063263,
          -1.8817218919426104,
          -1.8819107626301796,
          -1.8811612777162905,
          -1.8794837294251745,
          -1.8768894669940626,
          -1.873390885434803,
          -1.8690014108284283,
          -1.8637354820811682,
          -1.8576085290934437,
          -1.8506369473182347,
          -1.842838068711509,
          -1.834230129105031,
          -1.8248322320604027,
          -1.8146643092923709,
          -1.8037470777788804,
          -1.792101993704628,
          -1.7797512034136862,
          -1.7667174915745745,
          -1.7530242267876586,
          -1.738695304889502,
          -1.723755090231397,
          -1.7082283552294206,
          -1.6921402185006744,
          -1.6755160819145563,
          -1.6583815668987985,
          -1.6407624503473461,
          -1.6226846004808826,
          -1.6041739130108101,
          -1.585256247953813,
          -1.565957367436801,
          -1.5463028748211918,
          -1.5263181554613134,
          -1.50602831939443,
          -1.4854581462398149,
          -1.4646320325617004,
          -1.4435739419262283,
          -1.4223073578560705,
          -1.400855239858558,
          -1.3792399826744361,
          -1.357483378865059,
          -1.3356065848264538,
          -1.3136300902895237,
          -1.2915736913371367,
          -1.2694564669412778,
          -1.2472967589971333,
          -1.2251121558061793,
          -1.2029194789373208,
          -1.1807347733740154,
          -1.1585733008362864,
          -1.1364495361496871,
          -1.1143771665186701,
          -1.092369093549444,
          -1.0704374378573445,
          -1.0485935460858078,
          -1.0268480001583076,
          -1.0052106285808766,
          -0.9836905196110238,
          -0.9622960361088417,
          -0.941034831887682,
          -0.9199138693848784,
          -0.8989394384773713,
          -0.8781171762726441,
          -0.8574520877118825,
          -0.8369485668296511,
          -0.816610418522365,
          -0.7964408806863814,
          -0.776442646595476,
          -0.7566178873966012,
          -0.736968274612174,
          -0.7174950025464384,
          -0.6981988105027529,
          -0.6790800047277393,
          -0.6601384800071581,
          -0.6413737408469729,
          -0.6227849221813482,
          -0.6043708095572515,
          -0.58612985875281,
          -0.5680602147936716,
          -0.5501597303382303,
          -0.532425983408781,
          -0.5148562944513693,
          -0.4974477427124051,
          -0.4801971819249225,
          -0.46310125530177276,
          -0.4461564098370383,
          -0.42935890992051,
          -0.4127048502733062,
          -0.39619016821552855,
          -0.37981065527937735,
          -0.36356196818332004,
          -0.3474396391848254,
          -0.3314390858307866,
          -0.31555562012614397,
          -0.29978445714238433,
          -0.28412072308852715,
          -0.26855946286800264,
          -0.25309564714541155,
          -0.23772417894764453,
          -0.2224398998241565,
          -0.20723759559144073,
          -0.1921120016868744,
          -0.1770578081571641,
          -0.1620696643066311,
          -0.14714218303049426,
          -0.13226994485823584,
          -0.11744750173198458,
          -0.10266938054472192,
          -0.08793008646293607,
          -0.07322410605820187,
          -0.058545910271988244,
          -0.04388995723783976,
          -0.02925069498494871,
          -0.014622564046988798
         ],
         "yaxis": "y"
        }
       ],
       "layout": {
        "autosize": true,
        "legend": {
         "tracegroupgap": 0
        },
        "template": {
         "data": {
          "bar": [
           {
            "error_x": {
             "color": "#2a3f5f"
            },
            "error_y": {
             "color": "#2a3f5f"
            },
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "bar"
           }
          ],
          "barpolar": [
           {
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "barpolar"
           }
          ],
          "carpet": [
           {
            "aaxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "baxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "type": "carpet"
           }
          ],
          "choropleth": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "choropleth"
           }
          ],
          "contour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "contour"
           }
          ],
          "contourcarpet": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "contourcarpet"
           }
          ],
          "heatmap": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmap"
           }
          ],
          "heatmapgl": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmapgl"
           }
          ],
          "histogram": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "histogram"
           }
          ],
          "histogram2d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2d"
           }
          ],
          "histogram2dcontour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2dcontour"
           }
          ],
          "mesh3d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "mesh3d"
           }
          ],
          "parcoords": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "parcoords"
           }
          ],
          "pie": [
           {
            "automargin": true,
            "type": "pie"
           }
          ],
          "scatter": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter"
           }
          ],
          "scatter3d": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter3d"
           }
          ],
          "scattercarpet": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattercarpet"
           }
          ],
          "scattergeo": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergeo"
           }
          ],
          "scattergl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergl"
           }
          ],
          "scattermapbox": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattermapbox"
           }
          ],
          "scatterpolar": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolar"
           }
          ],
          "scatterpolargl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolargl"
           }
          ],
          "scatterternary": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterternary"
           }
          ],
          "surface": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "surface"
           }
          ],
          "table": [
           {
            "cells": {
             "fill": {
              "color": "#EBF0F8"
             },
             "line": {
              "color": "white"
             }
            },
            "header": {
             "fill": {
              "color": "#C8D4E3"
             },
             "line": {
              "color": "white"
             }
            },
            "type": "table"
           }
          ]
         },
         "layout": {
          "annotationdefaults": {
           "arrowcolor": "#2a3f5f",
           "arrowhead": 0,
           "arrowwidth": 1
          },
          "autotypenumbers": "strict",
          "coloraxis": {
           "colorbar": {
            "outlinewidth": 0,
            "ticks": ""
           }
          },
          "colorscale": {
           "diverging": [
            [
             0,
             "#8e0152"
            ],
            [
             0.1,
             "#c51b7d"
            ],
            [
             0.2,
             "#de77ae"
            ],
            [
             0.3,
             "#f1b6da"
            ],
            [
             0.4,
             "#fde0ef"
            ],
            [
             0.5,
             "#f7f7f7"
            ],
            [
             0.6,
             "#e6f5d0"
            ],
            [
             0.7,
             "#b8e186"
            ],
            [
             0.8,
             "#7fbc41"
            ],
            [
             0.9,
             "#4d9221"
            ],
            [
             1,
             "#276419"
            ]
           ],
           "sequential": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ],
           "sequentialminus": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ]
          },
          "colorway": [
           "#636efa",
           "#EF553B",
           "#00cc96",
           "#ab63fa",
           "#FFA15A",
           "#19d3f3",
           "#FF6692",
           "#B6E880",
           "#FF97FF",
           "#FECB52"
          ],
          "font": {
           "color": "#2a3f5f"
          },
          "geo": {
           "bgcolor": "white",
           "lakecolor": "white",
           "landcolor": "#E5ECF6",
           "showlakes": true,
           "showland": true,
           "subunitcolor": "white"
          },
          "hoverlabel": {
           "align": "left"
          },
          "hovermode": "closest",
          "mapbox": {
           "style": "light"
          },
          "paper_bgcolor": "white",
          "plot_bgcolor": "#E5ECF6",
          "polar": {
           "angularaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "radialaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "scene": {
           "xaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "yaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "zaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           }
          },
          "shapedefaults": {
           "line": {
            "color": "#2a3f5f"
           }
          },
          "ternary": {
           "aaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "baxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "caxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "title": {
           "x": 0.05
          },
          "xaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          },
          "yaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          }
         }
        },
        "title": {
         "text": "velocidad del seguidor respecto al giro de leva"
        },
        "xaxis": {
         "anchor": "y",
         "autorange": true,
         "domain": [
          0,
          1
         ],
         "range": [
          0,
          179
         ],
         "title": {
          "text": "theta[deg]"
         },
         "type": "linear"
        },
        "yaxis": {
         "anchor": "x",
         "autorange": true,
         "domain": [
          0,
          1
         ],
         "range": [
          -1.9864613605540784,
          0.10455059792389887
         ],
         "title": {
          "text": "velocidad seguidor[m/s]"
         },
         "type": "linear"
        }
       }
      },
      "image/png": "iVBORw0KGgoAAAANSUhEUgAAA5UAAAHCCAYAAAB/vO21AAAgAElEQVR4Xuy9Z5Bc1bn3+9+7RxrlLJFsgk00OUtCJJENBoP9cmycyDicet8P9/1wq+6tut9u3VB171t1nTAHg20O9uFgcs6gjMgggslgMgjlkWamd99ae6tRa9Q9vXavp2c6/LbLhU2v9fTav/X09P71SlGpVCqJCwIQgAAEIAABCEAAAhCAAAQg0ACBCKlsgBpVIAABCEAAAhCAAAQgAAEIQCAlgFSSCBCAAAQgAAEIQAACEIAABCDQMAGksmF0VIQABCAAAQhAAAIQgAAEIAABpJIcgAAEIAABCEAAAhCAAAQgAIGGCSCVDaOjIgQgAAEIQAACEIAABCAAAQggleQABCAAAQhAAAIQgAAEIAABCDRMAKlsGB0VIQABCEAAAhCAAAQgAAEIQACpJAcgAAEIQAACEIAABCAAAQhAoGECSGXD6KgIAQhAAAIQgAAEIAABCEAAAkglOQABCEAAAhCAAAQgAAEIQAACDRNAKhtGR0UIQAACEIAABCAAAQhAAAIQQCrJAQhAAAIQgAAEIAABCEAAAhBomABS2TA6KkIAAhCAAAQgAAEIQAACEIAAUkkOQAACEIAABCAAAQhAAAIQgEDDBJDKhtFREQIQgAAEIAABCEAAAhCAAASQSnIAAhCAAAQgAAEIQAACEIAABBomgFQ2jI6KEIAABCAAAQhAAAIQgAAEIIBUkgMQgAAEIAABCEAAAhCAAAQg0DABpLJhdFSEAAQgAAEIQAACEIAABCAAAaSSHIAABCAAAQhAAAIQgAAEIACBhgkglQ2joyIEIAABCEAAAhCAAAQgAAEIIJXkAAQgAAEIQAACEIAABCAAAQg0TACpbBgdFSEAAQhAAAIQgAAEIAABCEAAqSQHIAABCEAAAhCAAAQgAAEIQKBhAkhlw+ioCAEIQAACEIAABCAAAQhAAAJIJTkAAQhAAAIQgAAEIAABCEAAAg0TQCobRkdFCEAAAhCAAAQgAAEIQAACEEAqyQEIQAACEIAABCAAAQhAAAIQaJgAUtkwOipCAAIQgAAEIAABCEAAAhCAAFJJDkAAAhCAAAQgAAEIQAACEIBAwwSQyobRURECEIAABCAAAQhAAAIQgAAEkEpyAAIQgAAEIAABCEAAAhCAAAQaJoBUNoyOihCAAAQgAAEIQAACEIAABCCAVJIDEIAABCAAAQhAAAIQgAAEINAwAaSyYXRUhAAEIAABCEAAAhCAAAQgAAGkkhyAAAQgAAEIQAACEIAABCAAgYYJIJUV6A486eL0/6167PqGgVpVbEZbLGKGxAipa8V1tOJ0872PFvNmv2+n92kz7q8ZMZvdz8SHAAQgAAEIQKA+AaRyBKUyzwNVnrL1uzkrYREzJEZIXd97HMlyee4nT9mRvId2fa9W4NmsNjQrbt6+bkY7mhEz731RHgIQgAAEIAABewJIJVKZK6tCHgpD6uZq5AgVznM/ecqOUPPb+m1agWez2tCsuHk7vBntaEbMvPdFeQhAAAIQgAAE7AkglSMolXm6rxkPXxYxQ2KE1M3DrhXLdvO9N6M/WoFnK7ShGWzLMZtxf82I2UwGxIYABCAAAQhAwI9AW0tlrQeUav++/O8qsQxdO1kv3nB13WvV3sP9+/L75Ilffq/KNtaLX9m+WmUr21MvRfLECOFbqx15YjbaN0N51Oujav1RK4+q3ZdP2eHyspLJcGt/K++jWh0ftrVyuhaDoTGrtS/kfct95ZOXvu9TrY98P2d5Bcmn3ZXMfTgP/dtS73OQ57NW7W+QT04M93el3ucr5O/zcCzy/N2r93eR1yEAAQhAAAIQ2JFAW0tltQew4YSynhBY1y23bziprPeQNbTNPiKcJ2a9h8xG38+XZZ73HxrT9z3y8Agt24z6viJZ60eFZvZhrbaF9M1wDOv9QOMjZfW+CNz7N8osTz7naetwOeDLutlt89ngzLetvp+jWvF8+q9eHvA6BCAAAQhAAAL+BDpeKocbTagnKb51fUcs6r1fNSmo96A2EjGHa5cvo1oP0NVStV5Mx6ReGRc3T7lyO3wfZn1/0KgV17f9ebj55I/v+9Yrl1fu6sXz6S/L+/P/E5mV9JWhRvK5fO/D5WCevKyXyz4cQ/PbV2B986KRz5HvfebNBcpDAAIQgAAEILAjAaRymOmpvg88IymVlSMWld2Z9yF/uA+D733XE548wlvtAXDow7bvQ2Ll++a5l+Hux0cq8ryXVVnfh3cf0ajGbbg+yNP/vvfb6Gcp7/3V+zKo9zmrd++N5CpSuX2vhHzmfPqvXg7wOgQgAAEIQAAC/gTaXirLD3eVUuWzDtFHyJr9IOwbP8/DZt6Y1VIlT4xaD28+fH3EdmiZeuumhr5vnnvpJqkcjn09xvWmkVfLV988aQWp9JGZbpZKn9zx/bHDNy+GSnqtv/e1+sU3r/y/OikJAQhAAAIQgEAlgY6RymoSk+fBr1pZXyHxfWDJM3LnW9a3XB4WvvedJ2beskM/ppUPn/WmtQ59AHX/f7hNY3wkyUc0rLjl6VPfh/dqopf3T+HQPqjXp9VGPvNO57a8P5/Paa0yPv2ft615BChPu/L0tVXO+uaSZW6X37PRz69vmykHAQhAAAIQgEB9AkhlBaM8DzwWD8wWD3SNtnm41LBoV7X4Pg/15QftehKYJxZSua038nCr1wdI5cUp2BBR9pVVpHLHHEYq63/BUwICEIAABCAwUgQ6QirzPNwOBese1vLuztrog2DeepUPrMPVHfpgm6dsrUTLE6OehPqs96xsR15OteTHp19D2OVtZ5738hl9sfphYCj7WiPBvvdb6/MYkiehP57kkela/eTTf836PNVjN5ptK99z5d/SRjjU+xzX+xtRL+98fgAYqS9e3gcCEIAABCDQaQS6QiorH3qqdWA96Sk/0FXWHW4Up1a5eqMN5Xr1Hurrlat8uPIpW+8B0DdGNU6VD3K+D/bV2j/cA2G9983LY2i8ev1R6/gCH24+uZWH29BcH24UrR63PG0b7nM19LV67+vb/8O1z6ftoXmft19C8qree4Xcb97PR63+8ZE2Hzke2i8+I+aVdXw5d9qXOfcDAQhAAAIQGE0CHSOVowmR925PAvUe1Nvzrka21TAM4w2/MH7UhgAEIAABCECgNQggla3RD7SiiQSqTcvjYd4GOBz9OJKDfpwoBQEIQAACEIBAexJAKtuz32h1DgI+0y1zhKNoBQGk0i8dyEE/TpSCAAQgAAEIQKA9CSCV7dlvtBoCEIAABCAAAQhAAAIQgEBLEEAqW6IbaAQEIAABCEAAAhCAAAQgAIH2JIBUtme/0WoIQAACEIAABCAAAQhAAAItQQCpbIluoBEQgAAEIAABCEAAAhCAAATakwBS2Z79RqshAAEIQAACEIAABCAAAQi0BAGksiW6gUZAAAIQgAAEIAABCEAAAhBoTwJIZXv2G62GAAQgAAEIQAACEIAABCDQEgSQypboBhoBAQhAAAIQgAAEIAABCECgPQkgle3Zb7QaAhCAAAQgAAEIQAACEIBASxBAKluiG2gEBCAAAQhAAAIQgAAEIACB9iSAVLZnv9FqCEAAAhCAAAQgAAEIQAACLUEAqWyJbqAREIAABCAAAQhAAAIQgAAE2pMAUtme/UarIQABCEAAAhCAAAQgAAEItAQBpLIluoFGQAACEIAABCAAAQhAAAIQaE8CSGV79huthgAEIAABCEAAAhCAAAQg0BIEkMqW6AYaAQEIQAACEIAABCAAAQhAoD0JIJXt2W+0GgIQgAAEIAABCEAAAhCAQEsQQCpbohtoBAQgAAEIQAACEIAABCAAgfYkgFS2Z7/RaghAAAIQgAAEIAABCEAAAi1BAKlsiW6gERCAAAQgAAEIQAACEIAABNqTAFLZnv1GqyEAAQhAAAIQgAAEIAABCLQEAaSyJbqBRkAAAhCAAAQgAAEIQAACEGhPAkhle/YbrYYABCAAAQhAAAIQgAAEINASBJDKlugGGgEBCEAAAhCAAAQgAAEIQKA9CSCV7dlvtBoCEIAABCAAAQhAAAIQgEBLEEAqW6IbaAQEIAABCEAAAhCAAAQgAIH2JIBUtme/0WoIQAACEIAABCAAAQhAAAItQQCpbIluoBEQgAAEIAABCEAAAhCAAATakwBS2Z79RqshAAEIQAACEIAABCAAAQi0BAGksiW6gUZAAAIQgAAEIAABCEAAAhBoTwJIZXv2G62GAAQgAAEIQAACEIAABCDQEgSQypboBhoBAQhAAAIQgAAEIAABCECgPQkgle3Zb7QaAhCAAAQgAAEIQAACEIBASxBAKluiG2gEBCAAAQhAAAIQgAAEIACB9iSAVLZnv9FqCEAAAhCAAAQgAAEIQAACLUEAqWyJbqAREIAABCAAAQhAAAIQgAAE2pMAUtme/UarIQABCEAAAhCAAAQgAAEItAQBpLIluoFGQAACEIAABCAAAQhAAAIQaE8CSGV79huthgAEIAABCEAAAhCAAAQg0BIEkMqW6AYaAQEIQAACEIAABCAAAQhAoD0JIJXt2W+0GgIQgAAEIAABCEAAAhCAQEsQQCpbohtoBAQgAAEIQAACEIAABCAAgfYkgFS2Z7/RaghAAAIQgAAEIAABCEAAAi1BAKlsiW6gERCAAAQgAAEIQAACEIAABNqTAFLZnv1GqyEAAQhAAAIQgAAEIAABCLQEAaSyJbqBRkAAAhCAAAQgAAEIQAACEGhPAkhle/YbrYYABCAAAQhAAAIQgAAEINASBJBKg2748Is+gyiEcAR2njFOn365RUmpBBADAuPHFjSut6Av1/cbRCOEIzBrSq/W9Q2ofyABiAGBMYVY0yaP0WdrthhEI4QjMHXiGA0WS9q4eRAgRgR2nTlefNcbwZQ0cVyPegqR1m4csAva5ZHmTBun1eu3pJ99rsYIuM85V+MEkMrG2X1Vky8aA4hbQyCVdixdJKTSlidSac8TqbRnilTaM0UqbZkilbY8XTSkMpwpUhnGEKkM45fWRioNICKVdhArIiGV9lgZqbRlilTa8nTRkEp7pkilLVOk0pYnUmnDE6kM44hUhvFDKg34VYZgpNIWKFJpy5ORSnueSKU9U6TSnilSacsUqbTliVTa8EQqwzgilWH8kEoDfkilMURGKpsHlDWV5myRSnOkjFTaIxVSaQsVqbTliVTa8EQqwzgilWH8kEoDfkilMUSksnlAkUpztkilOVKk0h4pUmnMFKk0BsqaShOgSGUYRqQyjB9SacAPqTSGiFQ2DyhSac4WqTRHilTaI0UqjZkilcZAkUoToEhlGEakMowfUmnAD6k0hohUNg8oUmnOFqk0R4pU2iNFKo2ZIpXGQJFKE6BIZRhGpDKMH1JpwA+pNIaIVDYPKFJpzhapNEeKVNojRSqNmSKVxkCRShOgSGUYRqTSg9+BJ128XalVj12/3f/nSBEPiJ5F2P3VE5RnMXZ/9QSVoxhHiuSA5VEUqfSAlLMIu7/mBOZRnI16PCDlKIJU5oDlWZRzKj1BDVMMqQxjiFTW4eeEcqhEDv13SGVYElbWRirtWLpISKUtTxcNqbRlilTa8nTRkEp7pkilLVOk0pani4ZUhjNFKsMYIpVIZVgGGddGKm2BIpW2PJFKe55IpT1TpNKeKVJpyxSptOWJVNrwRCrDOCKVBlK5vm8wrBeo/RWBSeN7tLFvUCWYmBAYU4jUU4jV1180iUcQaUJvQVsGEhUTstQiHwpRpHG9sTZuJkcteLoY48bEcunZP5hYhez6OJPH94jvers0GNsTK46kzQPkqBVVJ+p9WwbTzz5XYwTc55yrcQJIZaBU/u//z6B+dGFBe3wtarwXqAkBCEAAAhCAAAQgAAEIQKBNCSCVgVJ5+X8b0Izp0n//r5HGj2/TLGihZjNSadsZjFTa8nTRGKm0ZcpIpS1PF42RSnumjFTaMmWk0pani8ZIZeNMN2+R3nlXOvpQRiobpyghlYFS6UYq33q3pP32LelHP2D6VkgyurqsqQwluH191lTa8nTR2KjHlilrKm15umisqbRnyppKW6asqbTl6aKxUU9+pmvWSsuWx3r6mVhRJP3m/x6TPwg1viKAVAZK5RerS/rf/o9BuV85zjw90fy5rA8I+XwhlSH0dqyLVNryRCrteSKV9kyRSnumSKUtU6TSlidSmY/nBx9GWros1ourti1d2/ubJf3P/3VsvkCU3o4AUumREPXOqXx8xWb95caC4li64tKidtuVVdIeWKsWQSobJVe9HlJpyxOptOeJVNozRSrtmSKVtkyRSlueSGV9nu7J/NVXIy1dHuvd9zKZ7ClIhxyc6Lh5Jc2eXRK7v9bnOFwJpDKMX1rbnVP5wEOxFi+NNWWy9MufD2oC6ysbIotUNoStZiWk0pYnUmnPE6m0Z4pU2jNFKm2ZIpW2PJHK2jwHBqVnno21bEWk1aszmZw4QTr6qETHHpOk/7t8IZVheYlUhvH7SiqTRPrjnwp67/1Ie+1Z0sU/LYr9YPPDRSrzMxuuBlJpyxOptOeJVNozRSrtmSKVtkyRSlueSOWOPDdskJY/GWvl07H6+rLXZ88qaf7ckg49NElHKYdeSGVYXiKVYfy+kkr3PzZslH792x5t6pNOOTnRicezvjIvXqQyL7HhyyOVtjyRSnueSKU9U6TSnilSacsUqbTliVRu4/nZZ1E6c/CFlyIVt+6f+Y29nEwm2nef4ZenIZVheYlUhvHbTird/3n7nUjX/7kgN0x52cVF7f511lfmQYxU5qFVvyxSWZ9R3hLs/pqX2PDlkUpbni4aUmnPFKm0ZYpU2vJEKqU33szWS7p/uqtQkA4+qKTj5iXaaY7fszhSGZaXSGUYvx2k0v2LRx6L9dgTsSZNzNZXun9y+RFAKv04+ZZCKn1J+ZdDKv1Z+ZREKn0o5SuDVObj5VMaqfSh5F8GqfRn5VuyG48UKSbSCy/GWros0iefZjLp9jRJ10senWjSJF96WTmkMh+voaWRyjB+VaWyVJKu/0shHbV0I5VuxNKdf8NVnwBSWZ9RnhJIZR5afmWRSj9OvqWQSl9S/uWQSn9WviWRSl9SfuWQSj9OeUp1k1T2bZZWPhVrxZOx1m/IKM2cWdK8Y0s6/LBEY3rykNtWFqlsjFu5FlIZxq+qVLp/6dZVuvWVbp2lW1vp1lhy1SeAVNZnlKcEUpmHll9ZpNKPk28ppNKXlH85pNKflW9JpNKXlF85pNKPU55S3SCVH38cafnKSC++FGtgIKPjNsdM10vuWwreIBOpzJNxO5ZFKsP41ZRK98I770bpjrDu+umPinIHq3INTwCptM0QpNKWp4uGVNoyRSptebpoSKU9U6TSlilSacvTRetkqXzuhUhProz1zw+2Tfs7+MCSjl+QaOed7J6tkcqwvEQqw/gNK5XuxScWx3rokTid4+3WV7pzLLlqE0AqbbMDqbTliVTa80Qq7ZkilfZMkUpbpkilLc9OlMr+funJp9z5krHWr8949fRIRxyW6PjjEk2das8QqQxjilSG8asrla7AX24s6PU3svWVl1+ydX9jg/ftxBBIpW2vIpW2PJFKe55IpT1TpNKeKVJpyxSptOXZSVLpzpdcsizWU0/H2tKfcRo7Jtt857j5SVM3v0Qqw/ISqQzj5yWVmzdLv/5dj9atV7q18Rmnsb6yFnak0iAhK0IglbY8kUp7nkilPVOk0p4pUmnLFKm05dkJUvnll5GeWBLp+edjDW4df5k8WZp3bKKjj0zU22vPbGhEpDKMMVIZxs9LKl2hDz6MdM0fC0oS6ScXFbXP3nZzwA1uoWVCIJW2XYFU2vJEKu15IpX2TJFKe6ZIpS1TpNKWZztL5UcfR3p8UaxXXo3kTk9w1+zZJS2YV9IhhyQqxPasakVEKsNYI5Vh/Lyl0hV0h7Le90CsceOkX15Z1LRpiOVQ/EilQUJWhEAqbXkilfY8kUp7pkilPVOk0pYpUmnLsx2l0i0LW7w0To/fK1977lFKZ/Ttt+/oPB8jlWF5iVSG8cslla7wjf9R0KuvReluVVddURzRX2AMbrXpIZBKW8RIpS1PpNKeJ1JpzxSptGeKVNoyRSptebaLVCYl6aWXIi1aGuuTTzKZdOe4H7B/Kd18Z7ddR0cmy72BVIblJVIZxi+3VLpFx7/5fY/WrJGOPTrR2WexvrKyC5BKg4SsCIFU2vJEKu15IpX2TJFKe6ZIpS1TpNKWZ6tL5cCg9PQzsZYui7VmbXbvbifXww9NtGB+SdOnj65MIpU2+YhUGnD88Iu+XFE+/iTS1dcUVEyki/6lqP33a40PU66baFJhpNIWLFJpyxOptOeJVNozRSrtmSKVtkyRSluerSqVfZulZcvj9IzJTVsflcePl445KtG8uUl63F4rXYxUhvUGUhnGL62dVypdHXf2zl33xOodK/3iyqJmzEAsHRek0iAhK0IglbY8kUp7nkilPVOk0p4pUmnLFKm05dlqUrlunbRoSaxnnos1MJDd67Sp0vx5iY48PNGYMfb3bxERqQyjiFSG8WtYKl3Fm/5e0EuronSXq19cUUynAnT7hVTaZgBSacsTqbTniVTaM0Uq7ZkilbZMkUpbnq0ilZ99FumxRbFWrYrk1k+6a5edS1owP9GBB5YUb9uTxx6AQUSkMgwiUhnGL0gq3a83v7m6oNWrIx1xWKLvnsv6SqTSICErQiCVtjyRSnueSKU9U6TSnilSacsUqbTlOdpS+dbb2U6ub7y5zRq/+Y1MJt0/2+VCKsN6CqkM4xckla6y+1Xnd9cUNDgoXfDdog47pH0+fAbodgiBVNpSRSpteSKV9jyRSnumSKU9U6TSlilSactzNKTSPa2+/EqkxUvi9Cx2d8WxdNC3Sjp+QaKd5rTf8yxSGZaXSGUYv2CpdAHcnPPb7ojT6a9uGqybDtutF1Jp2/NIpS1PpNKeJ1JpzxSptGeKVNoyRSpteY6kVBaL2XPrkmVROtPOXWPHSEcekaRnTE6ZYn9vIxURqQwjjVSG8TORShfkltsKeu6FKN2w51dXFVt2EbMBrmFDIJW2hJFKW55IpT1PpNKeKVJpzxSptGWKVNryHAmp3LJFWrEy1vIVsTZszNo/caI095hExx6TaFyv/T2NdESkMow4UhnGz0wq3fRXNw3WTYc96MCSLvxe0aBl7RcCqbTtM6TSlidSac8TqbRnilTaM0UqbZkilbY8mymVGzZIS5bFeurpWO6sdXfNnFHS/HklHX5Yop6C/b2MVkSkMow8UhnGz0wqXSA3jcBt3OM28PnO2YmOPrL7Nu5BKg0SsiIEUmnLE6m054lU2jNFKu2ZIpW2TJFKW57NkEr3TPr4olgvvBil56q762u7ZZvvHHBASS2+kWtDgJHKhrB9VQmpDONnKpUu2EsvR7rp5oIKsXTVFUXtvFN3ra9EKg0SEqm0hTgk2qwpvVrXN6D+ge770acZYJFKe6pIpT1TpNKWKVJpy9NSKt2mO04mX3stknsCdfK4776ZTO6xe2c/kyKVYXmJVIbxM5dKF/DOu2OtfDrWtGnSr34+qN6xBo1skxBIpW1HMVJpy9NFQyptmSKVtjxdNKTSnilSacsUqbTlaSGVr/0j0qIlsd57PxuDLBSkQw5OdPxxJc2a2dkyWe4NpDIsL5HKMH5NkUo3zeDqawr6+JNI++9X0kX/0j3rK5FKg4RkpNIWIiOVTeWJVNrjRSrtmSKVtkyRSluejUqle9584cVYi5dG6Z4e7nIb7hx1ZKL5cxNNmmTfzlaOiFSG9Q5SGcavKVLpgq5ZE+k3vy+ki6LPOiPRvGO7Y6odUmmQkEilLUSksqk8kUp7vEilPVOk0pYpUmnLM69U9vcrnRG3bEWsdeuytkyZLM2bm+3nMbaLZshV9gRSGZaXSGUYv6ZJpQv86muRbvyPQnqY7BWXFrXbrp0//QCpNEhIpNIWIlLZVJ5IpT1epNKeKVJpyxSptOXpK5UbN0nLlsd68qlYmzdnbZgzu6Tj5pfSqa5uP49uvpDKsN5HKsP4NVUqXfB7789+SXK/IP3rLwY1bpxBg1s4BFJp2zmsqbTl6aKxptKWKVJpy9NFQyrtmSKVtkyRSlue9aTyyy+jdIrrs8/HckfYuWvPPbLNd/bdp/MHLHxpI5W+pKqXQyrD+DVdKpNEuuaPBbnduPbZu6SfXNTZ6yuRSoOErAiBVNryRCrteSKV9kyRSnumSKUtU6TSlmctqfzo40hPLI718iuRSiUpiqQD9i/pxOMT7bIzMjm0F5DKsLxEKsP4NV0q3RusWy/9+nc96VSF005xO3F17vpKpNIgIZFKW4hDojFSaYsXqbTl6aIhlfZMkUpbpkilLc+hUvnGm25kMtZbb2eb7/T0SIcfmmjB/JKmT0cma9FHKsPyEqkM4zciUune5PU3Iv3lxkL6K9NlFxe1+9c7848CUmmQkEilLUSksqk8kUp7vEilPVOk0pYpUmnL00WbNWWcHl/er8cXR/r440wmx4+Xjj060dxjE00Yb/+enRYRqQzrUaQyjN+ISaV7owcfjtMzhCZPzs6v7MQ/EEilQUIilbYQkcqm8kQq7fEilfZMkUpbpkilHU+3RvLpZ2MtX1HQF6uzAQe3D8eC4xIdeUSiMT1279XpkZDKsB5uWCoPPOniht551WPXN1SvlSt9+EXfiDTPra/8458K6cG0e+1Z0sU/LSr7LapzLqTSti9ZU2nL00Vj+qstU6TSlqeLhlTaM0UqbZkileE8N2+RVj4Vp7u5btiYxdt1F7eTa6IDv1VS3GkPiOHI6kZAKusiGrZAkFTmFUQnonnrhN3eyNQeKal0d7Pera/8fY/6+qSTT0zS/3bShVTa9iZSacsTqbTniVTaM0Uq7ZkilbZMkcrGebr9NZYsy04GcOdNpt9Ls0r6/nd6tPue/RosdubyqMaJ+ddEKv1ZVSuJVIbxS2uPpFS69yrqGYoAACAASURBVHv7nUjX/7mQvrcbrXSjlp1yIZW2PYlU2vJEKu15IpX2TJFKe6ZIpS1TpDI/TyeTS5dnMrllS1Z/6lRp4UmJDjsk0U7Tx2n1+i1IZX60X9VAKgPgSUIqw/iNilS6N3308Tj974QJ0q+uGkzXWXbChVTa9iJSacsTqbTniVTaM0Uq7ZkilbZMkUp/nl/J5PJYW7aOTE6aJJ2wINHcY7bNVpszDan0p1q9JFIZRrBhqQx7286qPdIjlY6eO2/o+r8U0lFLtxPspT8rKo7bnytSaduHSKUtT6TSnidSac8UqbRnilTaMkUq6/N0o5HpyOTyWG79pLucTLpj5Y4+KlFPNmHtqwuprM+0Xgmksh6h4V9HKsP4pbVHQyrd+27qk3792550gfaC+YlOP7X911cilQYJWRECqbTliVTa80Qq7ZkilfZMkUpbpkhlbZ5fyeSKOD2fPJXJidlurk4ma+3milSG5yhSGcbQTCqHbsJT3h22EzfmGYp8tKTStcPtBHvt9YV05PInFxW1z97tvb4SqQz7QA+tjVTa8kQq7XkilfZMkUp7pkilLVOkckeeTibdekk3OlmWyYlOJucnOubo+keDIJXhOYpUhjE0kcpqQlmWyU7d8bUS+2hKpWvHE4tjPfRIrHHjpH/9xWB6PlG7Xkilbc8hlbY8kUp7nkilPVOk0p4pUmnLFKncxtPJ5PInYy1dFqtv68jkxAnZyKSPTJYjIZXhOYpUhjFEKsP4pbVHWyrd2OQNNxb0+huRdtu1pMsvLarQpusrkUqDhKwIgVTa8kQq7XkilfZMkUp7pkilLVOkUulxIOnI5BCZdOdMHutGJsfkY45U5uNVrTRSGcbQXCqHG7UMa2rr1h5tqXRk3FSJX/+uR+vWK90N7Ntntuf6SqTSNs+RSlueSKU9T6TSnilSac8UqbRl2s1S6WTSjUy6sybdmePucjv5Hzcv2801r0wyUmmXm0hlGEukMoxfS4xUlm/hgw8jXfPHgpJEuuhfitp/v/ZbX4lUGiQkI5W2EIdEmzWlV+v6BtQ/0J4/3DQVTgPBkcoGoNWpglTaM0UqbZl2o1SWZdKNTLqNFlOZHC+5kckQmUQq7XITqQxjaSKVrgnVNubphvWU7t5bYaSynAZugfd9D8TqHSv96udFTZvWXmKJVIZ9oIfWZqTSlqeLhlTaMkUqbXm6aEilPVOk0pZpN0nlwMDWkcml22RyvJPJrSOTY8fasGX6azhHpDKMoZlUhjWjvWu3klQ6kjf+R0GvvhZp551KuvKyonp62ocvUmnbV0ilLU+k0p4nUmnPFKm0Z4pU2jLtBqn8SibdyOSmjJ+TyflzE807NpGVTDJSaZebSGUYy4alsltGIX3wtppUbumXfvP7Hq1ZIx11RKJzz2mfaXpIpU/G+ZdBKv1Z+ZZkpNKXlF85pNKPU55SSGUeWn5lkUo/Tr6lOlkqnUyuWBlrydJYG8syOU6aP685MolU+mZd/XJIZX1Gw5VoWCpd0PKUV/e/u+E8ylogW00qXTs//iTS1dcUVEykC79f1EHfao9psEhl2Ad6aG2k0pani4ZU2jJFKm15umhIpT1TpNKWaSdKpZPJJ5+KtXjJNpl0R72VRyZ7e20ZDo3G9NdwvkhlGMMgqax862prKsOa1j61W1EqHT33x+2ue+J0J7FfXVXUjBmtL5ZIpW3eI5W2PJFKe55IpT1TpNKeKVJpy7STpHJgUHpyZazFbmRyY8bJyaSb4uqEstkyWe4ZpDI8R5HKMIZmUlluRjeOXraqVLo+uenvBb20KtLs2SX9/PJiw1tVh6WZf22k0p+VT0mk0odSvjKMVObjVa80UlmPUP7Xkcr8zOrVQCrrEcr3eidIpZPJlVtHJjeUZbJXmjd3ZGUSqcyXe8OVRirDWJpLZWVzumX0spWl0k3H+M3VBa1eHemgA0u68HvFsIxpcm2k0hYwUmnL00VDKm2ZIpW2PF00pNKeKVJpy7SdpbKaTLrRyPLIpBulHI2Lkcpw6khlGMOmSmW5aZ0ul60sla4PPvss0u+uKWhwUDrvO4mOPLx1N+5BKsM+0ENrI5W2PJFKe55IpT1TpNKeKVJpy7QdpXKwmI1MLloSa8OGjIeTSXfGpDseZLRkstwzSGV4jiKVYQxHRCrDmtj6tVtdKh3BZ5+LdesdcXq8yC+uKKbTYVvxQiptewWptOWJVNrzRCrtmSKV9kyRSlum7SSVZZl0G/CsL8vkWGnusa0hk0ilXW4ilWEszaSyci3l0CZ1+s6w7SCVrk9uua2g516I0g17fnFlUb1GB+6GpeD2tZFKS5oSUmnLE6m054lU2jNFKu2ZIpW2TNtBKp1MPvV0rEWLt5fJY7eOTLozJ1vpYqQyvDeQyjCGJlLZbmdWDhXg4aS3lixX1mkXqXTTX900WDcddv/9SrroX1pvfSVSGfaBHlobqbTliVTa80Qq7ZkilfZMkUpbpq0slV/JpBuZXJ/d99ix0rFHJ1owP1GrySQjlXa5iVSGsew6qawmwMNJsY8wt4tUulT5/ItIv7u6ILfQ/OyzkvSPZCtdSKVtbyCVtjyRSnueSKU9U6TSnilSacu0VaVyxcpYjy/atmZyTI/kRiaPP651ZRKptMtNpDKMJVIpqZuk0qXLSy9HuunmggqxdNUVRe28U+usr0Qqwz7QjFTa8qsWjd1fbRkjlbY8XTSk0p4pUmnLtJWk0j0BvfhSpEcejbX6yygbmRwjHbN1ZHLCBNt7b1Y0pr+Gk0UqwxiaSKVrgs+IXlhTbWo3MlI59J2HTpdtp5HK8r3cdU+sJ5+KNW2q9MurBkd917Jyu5BKmzwvR2Gk0pani4ZU2jJFKm15IpX2PF1EpNKWa6tI5T9ej3T/g7E++zyTyTFOJo/KRibbRSbLPYNUhucoUhnG0FQqazWllTbqySuV1e5paIy1GwfCemEUaheL0v/4rfThR9L++0pXXDwKjajyllMm9GhDX1FJqXVGT1uDTGOtGNvjdvyNtGlz662fbeyORr/WpHE92jxQ1GCRHLXojUIcaXxvQRv6Bi3CEUNKeSZJSVsGWmt5Qzt3jhv9bcfv+lZl3jsmVhxH6tsyOt9NH3wk3XqH9Pa7GaGJE6QF86Xj50vjR+mcydC+mjy+R5u2FFVM+G5qlKX7nHM1TsBEKltllNJnB9pmSOXGze35MPTFaun//H9L2tIvnXd2pIUnNJ5IVjUnjOvRpjblacXAMo57YO8pxNoyMDpf3Jb30iqxxo0tqH8wSR/aucIJxFGk3rHxqD1cht9B60VwPya59BwsIpVWveNG1tr1u96KgWUc970UR0r/lo7ktWaNdOd9JT31bPaubtOdM06JtGBuNkrZztf43h5t7h8Uv8k33ovuc87VOIGOkkofDM2Qynac/lpm9eprkW78j4LiWLr0Z0Xt/vXRfVBm+qtPFvuXYfqrPyvfkkx/9SXlV47pr36c8pRiTWUeWn5lmf7qx8m31EhPf92yRekGPMtXxHK7u/YUsnMmTzw+UW+vb6tbuxzTX8P7h+mvYQyRyirrQSvF00dC21kqXfrce3+sZStiTZoo/esvBzVhFM9eQirDPtBDayOVtjxdNKTSlilSacvTRUMq7ZkilbZMR0oq3WD9k25H1ydibeqT3MrJgw8u6bRTipo6xfaeRjsaUhneA0hlGEMTqXRNaJUpsD446p1TOfRe6pVvd6lMEumaPxb0wYeR9tqzpIt/Wkz/8I7GhVTaUkcqbXkilfY8kUp7pkilPVOk0pbpSEjlqpcjPfjwth1d3Uysc85KtPPOozsjy5bktmhIZThZpDKMoYlUDreW0TWvlTbqCcNVvXa7S6W7q3XrpV//rkebN0sLT0p00gkju86hTBaptM1QpNKWJ1JpzxOptGeKVNozRSptmTZTKv/5QaS7743TH8rdNXtWSaefmmi/fTtTJss9g1SG5yhSGcbQRCrDmtD+tTtBKl0vvP5GpL/cWFAUSRf/pJiOWo70hVTaEkcqbXkilfY8kUp7pkilPVOk0pZpM6TSnTH5wEOxXn4lk0m3pOfkkxIdeUSSbgrU6RdSGd7DSGUYw4alspHpro3UCbu9kandKVLpaLmpIouWxOm6Sre+0v1RHskLqbSljVTa8kQq7XkilfZMkUp7pkilLVNLqXRrJR99LNZTT8dyayjdLq7HzUu04LhEY9t8R9c81JHKPLSql0UqwxgilWH80tqdJJXufq69vqB334u0x+4lXXbxyB5FgVQaJGRFCKTSlidSac8TqbRnilTaM0UqbZlaSOXgoLR0eawnFsfq78/ad+ThiU5ZmIz4D+K2dBqLhlQ2xq2yFlIZxhCpDOPXkVK5YYP0m9/3aOMmae4xib595sitr0QqDRISqbSFOCQau7/a4kUqbXm6aEilPVOk0pZpqFS+8GKkBx4uaN26rF377F3Smaclmj175Jft2JJpPBpS2Ti7ck2kMoxhkFQ28taduGlPp41Uun51C92vva6QTiW54LyiDjt0ZP5QI5WNfKpq12Gk0pani4ZU2jJFKm15IpX2PF1EpNKWa6NS+c67ke66N9ann2aLJOfMyXZ03XOPkXlGsaVgGw2pDOeJVIYxbFgqw962s2p3olS6Hlr5dKw7745ViKUrLy9qlxHYhhuptP1sIJW2PJFKe55IpT1TRirtmSKVtkzzSuVnn0e674E43VDQXVOmSKcuLOrQQ0qjdgSaLZHwaEhlOEOkMowhUhnGL63dqVLp7u2W2wt67vlIkydJv/z5oCZOMAA2TAik0pYvUmnLE6m054lU2jNFKu2ZIpW2TH2lcsNG6aFHYj37XKxSSertlY4/LtH8uYl6emzb1O7RkMrwHkQqwxiaSGWn7urqi7aTpdIx+LfrCnrv/Uju4ODLL2nuxj1IpW/W+ZVDKv045SnF9Nc8tOqXRSrrM8pbAqnMS6x+eaSyPqM8JepJZf+AtHhJrMVLY7kNedx11BGJTl2YaEKTf9zOcx+tVBapDO8NpDKMIVIZxi+t3elS6Tbs+e3ve7R+g9K1lW6NZbMupNKWLFJpy9NFQyptmSKVtjxdNKTSnilSacu0llQmJenpZ+L0iBA3SumuA/Yv6YzTEs2YzrrJ4XoBqQzPUaQyjCFSGcavK6TS3eRHH0e65tqCBovSOd9OdMxRzdkRFqk0SMiKEEilLU+k0p4nUmnPFKm0Z4pU2jKtJpWv/SPSAw/Fcusn3bXbriWdfVair+2GTPrQRyp9KA1fBqkMY2gila4J3TwFttNHKssp9tKqSDf9vaA4ki75WTE9x9L6QiptiSKVtjyRSnueSKU9U6TSnilSacu0Uio//jjb0dUts3HX9OklnXZKooO+Zf+MYXsXrRUNqQzvD6QyjKGJVDqhHO7qxGNEKu+3W6TS3fP9D8ZasizW+PHSL68a1NQpYQk4tDZSacsTqbTliVTa80Qq7ZkilfZMkUpbpk4qN6yPdPOdiV56KZLTR/dcceLxiY49Jkl3nefKRwCpzMerWmmkMoyhiVSGNaH9a3eTVLrd1/50Q0FvvR2l50NddXlRYwx3YEMqbT8PSKUtT6TSnidSac8UqbRnilTaMd2yRVqytEeLlyndhKenoFQkTzohSXd35WqMAFLZGLfKWkhlGEOkMoxfWrubpNLd7+Yt0u/+UNCXX0bpAvofXmi3cQ9SaZCQFSGQSlueSKU9T6TSnilSac8UqQxnWkykFU/GenxRrL4+KYqkgw4s6fRTi+aznsJb234RkMrwPkMqwxiaSuXQabCdPu21jL7bpNLdt1tIf/W/FdTfL51+aqIF82027kEqwz7QQ2sjlbY8kUp7nkilPVOk0p4pUhnG9KWXIz34UKwv12TrJvfaU/reuZGmTBsIC0ztrwggleHJgFSGMTSTymob9XTL5j3dKJUu7V5/I9INNxakSPrZj4v6xl7hi+qRyrAPNFJpy69aNI4UsWWMVNrydNGQSnumSGVjTD/9LNIdd23bhGfWrJJOPyXRkYcW1FOItHYjUtkY2R1rIZXhJJHKMIYmUjmcPHaDWHarVLrUe+yJWI88FqfrIH5+RVEzZ4SJJVIZ9oFGKm35IZXN54lU2jNGKu2ZIpX5mLplMg8/EmvFymzHnfHjpFMWbjuOrNY5lfnehdKVBJDK8HxAKsMYIpVh/NLa3SyV7v7/elNBr7waafasbOOesWMbh4pUNs6uWk2mv9rydNEYqbRlilTa8nTRkEp7pkilP9OVT8epUG7qy+oce3SihScl6e6u5Qup9OfpWxKp9CVVuxxSGcYQqQzjh1RKGhhUur7y008j7bN3ST++qOhmxDZ0IZUNYatZCam05YlU2vNEKu2ZIpX2TJHK+kw/+STS7XfF+ucH2RPA13Yr6bvnJpoze8cZTEhlfZ55SyCVeYntWB6pDGNoIpWuCaypDOuIdq+9dp3026t70h3d3DlTp5zc2MY9SKVtJiCVtjyRSnueSKU9U6TSnilSWZupOyLkoUdiPflULHfs2MQJ0umnJTrs0KTmD8xIpX2OIpXhTJHKMIZmUlkWy8rmsPtrWOe0W+1334v0xz8V0i8Vd8yIO24k74VU5iU2fHmk0pYnUmnPE6m0Z4pU2jNFKqszfe75SPc/VNDGjdkRIUcfmejUhYnGjRu+D5BK+xxFKsOZIpVhDE2lMqwp7Vu729dUVvbcshWx7r0/1pgepesr58zJJ5ZIpe3nAKm05YlU2vNEKu2ZIpX2TJHK7Zl+9lk21fW997OprrvsUtJ3z0nSf/pcSKUPpXxlkMp8vKqVRirDGCKVYfzS2kjl9hBv+ntBL62K0sOMf3nV4HaL8+vhRirrEcr3OlKZj5dPaTbq8aHkXwap9GflWxKp9CXlXw6pzFi5s6kffjTWiidjJSWl3++nuSNCjqg91bUaZaTSP/d8SyKVvqRql0Mqwxg2LJVuDaXv1enTYJHK7TNhsChdc21BH30caY/dS7rkZ0XFnjv3IJW+nyq/ckilH6c8pZDKPLTql0Uq6zPKWwKpzEusfnmkUnrhpUj3P1DQ+g3p8dQ6/PBEp5+aaELFrq71SWYlkEpfUv7lkEp/VrVKIpVhDBuWysq3rXUWZTecUek4IJU7JqH70vnt73u0cZM095hE3z7Tb+MepDLsAz20NlJpy9NFQyptmSKVtjxdNKTSnmk3S+XnX0S6465Y77yb/Tq8004lnXdOku7u2uiFVDZKrnY9pDKcKVIZxrCpUuma1g1iiVRWT0K3rfi11xVUTKQLzivqsEPrfwEhlWEfaKTSll+1aEilLWOk0pYnUmnP00XsRqkcGJAefTzWsuVx+j0+rlc6ZWGiY45K0k15Qi6kMoRe9bpIZThTpDKMIVIZxi+tjVTWhuh2hrvl9oIKsXTZJcW6v2wilQYJWRGCkUpbni4aUmnLFKm05YlU2vPsRqlc9XKkex8oaN26jOdhh5R0xunF9LgQiwuptKC4fQykMpwpUhnGEKkM44dUevC7575Yy5+M0y+jf/3l4LBfSkilB9AcRZDKHLA8iyKVnqA8iyGVnqByFGP6aw5YnkW7ZaRy9ZfZVNe33s6GImfPzqa67v71+jONPFGmxZDKPLT8yiKVfpyGK4VUhjE0kUrXhGrTXLth6qu7d0Yqh09Ct0PcdX8qyJ1j6dZguBFLN3JZ7UIqwz7QQ2sjlbY8XTSk0pYpUmnL00VDKu2ZdrpUDg5Kjz0Ra8myWMWi1DtWOvmkRHOPTbw32stDHanMQ8uvLFLpxwmpDOdUK4KZVJbFsvKNOn3X1/K9IpX1E7SvT/rt1T1au07p2kq3xhKprM8ttARSGUpwx/pIpS1TpNKWJ1Jpz9NF7GSpfOXVSPfeX9CatRm7gw8s6awzipo0qTksXVSk0p4tUhnOlJHKMIamUhnWlPatjVT69d2nn0a6+t8KGhhUuhus2xV26MVIpR9L31JIpS8p/3JIpT8rn5JIpQ+lfGUYqczHy6d0J0rlmjWR7rg71htvZlNdZ80s6dxzEu25h+1U12p8kUqfrMtXBqnMx6taaaQyjCFSGcYvrY1U+kN0v4j+9aZCOp3GnV/pzrGsvJBKf5Y+JZFKH0r5yiCV+XjVK41U1iOU/3WkMj+zejU6SSrdWdKLFsdatCSWm/Y6dox04gmJjpuXKK6xNKUen7yvI5V5idUvj1TWZ1SvBFJZj9DwrwdJZXnNpPvncFenT4NFKvMl4cOPxnp8Uazx46VfXjWoqVO21Ucq87GsVxqprEco/+tIZX5mw9VAKm15umhIpT3TTpFKNyp5x90FrVmTMfrWASWdfWZRkyfbMxsuIlJpzxupDGeKVIYxDJLKsLfunNpIZb6+dGOTN9xY0OtvRJozp6SrLi9qTE8WA6nMx7JeaaSyHqH8ryOV+ZkhlbbM6kVDKusRyv96u0ul28/g7nsLevW1bKrrjOnZVNdv7NX8qa7VaCOV+XOwXg2ksh6h+q8jlfUZDVcCqQzjl9ZGKvND7O+Xfn9NQZ9/EemA/Uv64YXZxj1IZX6Ww9VAKm15umhIpS1TRiptebpoSKU903aVSreT6+KlsZ5YFKf7GbgfcI9fkOj44xIVCvacfCMilb6k/Mshlf6sapVEKsMYmkgl01/7wnqhS2t/+WWk3/2hoM1bpFNOTnTi8QlSaZwLSKUxUKTSHChSaY4UqbRH2pa7v7qzJt2Zk+7sSXft/c2Szj070bRpozM6WdktSKV9kiKV4UyRyjCGJlJZqwmcUxnWOd1Q233p/emGglSSfnxRUccf06tPv9yipDT6X3qdwB+ptO9FRiptmSKVtjwZqbTn6SK200jl+vXSPfcXtOrlTCanTVO6bnK/fVvnexWptM9TpDKcKVIZxrCpUuma1g1iyfTXsCR0U3MeeCjW2LHS//rfC4rH9COVYUi/qo1UGoGsCINU2jJFKm15IpX2PNtFKpNEWro81mOPx+ofkHoK0nHzs1lAPVv3LWgOnfxRkcr8zOrVQCrrEar/OlJZn9FwJZDKMH5pbaQyHOJNfy/opVWRZs+MdNUVgxo7tnV+UQ2/u9GLgFTas0cqbZkilbY8kUp7nu0gle+8m011dfsUuMttwOM24nEb8rTihVTa9wpSGc4UqQxjiFSG8UMqDfi5EO7crGuuLeijjyN9c6+SfvrjoqLsu5ErgABSGQCvRlWk0pYpUmnLE6m059nKUrlhg3TvAwW9+FL2hemO6DrrjGJ6VEgrX0ilfe8gleFMkcowhkhlGD+k0oBfOYTb8vzqa3q0YaPSnelOOyUxjN6doZBK+35HKm2ZIpW2PJFKe56tKpVPPhXrwYdjbdmS3fMJC7KprmPGNIeBZVSk0pJmFgupDGeKVIYxNJHK4XZ/XfXY9WEtbIPaTH+166S+Db36v/5HUcVEuvB7RR10YGv/2mp3582JhFTac0UqbZkilbY8kUp7nq0mlV+sjnTLbbHe/2c2OrnnHtlU11kz2+f7Eqm0z1OkMpwpUhnG0EQqw5rQ/rWRSrs+dOdU3v9Yv/5+W5xuMvDzK4qaM6d9vijtSNhEQiptOFZGQSptmSKVtjyRSnuerSKVSUlavCTWY0/EGhyUxo+Tzjwj0eGHtt+sHqTSPk+RynCmSGUYQ6QyjF9aG6k0gLg1hJNKd6TI7XdFWvl0nK4P+eVVgxo/3u49uikSUmnf20ilLVOk0pYnUmnPsxWk8tPPIt18S6yPP8lGJ/fdp6Tzzy1q4sTm3G+zoyKV9oSRynCmSGUYQxOpHG76a7l5nTwNFqkMS8LK2mWpdOdU/vFPBbkd7Xb/ekmXX1K0e5MuioRU2nc2UmnLFKm05YlU2vMcbal8fFGshx+N0xubOEH6ztmtvxFPvV5AKusRyv86Upmf2dAaSGUYQzOprCaNlWdUdvJ5lUhlWBLWksq+Pul3f+jRmrXSIQeV9P0LEMu8pJHKvMTql0cq6zPKUwKpzEPLr+zUiWM0WCxp4+ZBvwqUqkvAPWyO9He9G538+61xuiu6uw4+qKRzzip2xMwdpLJuyuUugFTmRrZDBaQyjGFTpdI1rRvEcqS/aMK6vLVrV45UupZ+9nmkq68ppAc5n7owSXe34/IngFT6s/ItiVT6kvIrh1T6ccpTCqnMQ8uv7EhKZZJITyyO9fgTcbppnRudPO87Re2/X+fsL4BU+uVdnlJIZR5a1csilWEMkcowfmltpNIA4tYQQ6XS/es334r0538vSCXpoh8Utd++nfPFakeueiSk0p4wUmnLFKm05emiIZX2TEdKKoeunXQ7oH/n250xOlnZK0ilfY4ileFMkcowhkhlGD+k0oBfZYhqUuled+dx3XVPrDE90pWXFbXTToilD3qk0odSvjJIZT5e9UojlfUI5X8dqczPrF6NZkulG510ayefWNS5o5NIZb0sC3sdqQzj52ojlWEMTaTSNaHamslumPrq7p2RyrAk9JFKV+be+2MtWxGnR4z85KJiujMs1/AEkEr7DEEqbZkilbY8XTSk0p5pM6Xy448j3XxbrE8/7by1k7V6gpFK+xxFKsOZIpVhDM2ksiyWlc3p5B1fK+8TqQxLQl+pdOX+cmNBr78Radaskq68tKhx4+zeuxMjIZX2vYpU2jJFKm15IpX2PF3EZkml29XVjVC6a4JbO3lOUQfs3/kzcZBK+zxFKsOZIpVhDE2lMqwp7VsbqbTru1rTX8vv4A58vuaPhXQ3vK/tVtKlPyuqp8fu/TstElJp36NIpS1TpNKWJ1Jpz7MZUunOm3TnTro1lO5yO5yf3SE7u/r0AFLpQylfGaQyH69qpZHKMIZIZRi/tDZSaQBxa4h6UumKbeqT/vBvBa3+MtI+e5f04x8WFWXfy1xDCCCV9imBVNoyRSpteSKV9jwtpdLt5up2dXW7u7p1lJMmSuee01k7u/r0AFLpQylfGaQyHy+kMpzX0AimUunWULqrPO21k8+mXA6mQAAAIABJREFUrASJVNolpo9UundbuzY7w9IJ5hGHJ/rudzhqpFovIJV2uVmOhFTaMkUqbXkilfY8raRyh9HJg7NzJ7txGQdSaZ+nSGU4U0YqwxiaSWVZIIeKZDeIJVIZloSVtX2l0tVxU2CvvS47w/LkE5P0v1zbE0Aq7TMCqbRlilTa8kQq7XmGSqUbnXzs8ViLlmwbnTz/vGI606ZbL6TSvueRynCmSGUYQxOpHG6X106Sylr3glSGJWGjUunqvfV2pD/fUFBSUjpa6UYtubYRQCrtswGptGWKVNryRCrteYZI5dDRyUMPztZOduPoZGXPIJX2eYpUhjNFKsMYIpUe/MrTel3RajvaIpUeED2L5BmpLId8/sVIf7+1kK6rdOsru/nX36GYkUrPxMtRDKnMAcujKFLpASlnEY4UyQnMo3je3V8ZnRweKlLpkXQ5iyCVOYFVKY5UhjE0kUrXhGrTXztplLLyHociRyrDkrCydiNS6eq7Ldnd1uxuJ1i3I6zbGZZLQirtswCptGWKVNrydNGQSnumeaTyw48i3eLOndy6s+uhh5R09pmMTlb2ClJpn6NIZThTpDKMoZlUlqWrsjmddk4l01/Dks2ndqNS6WLfdmesZ56N02lFV15W1KyZiCVS6ZN1+coglfl41SuNVNYjlP91pDI/s3o1fKSyWJQefTzWYrd2spTt7NrtaydrcUUq62Vc/teRyvzMhtZAKsMYmkplWFNav3YtqSy6bw8uEwKFOFKjPEsl6f/7Q1GrXi1p2lTpf/mfejRlskmz2jaIO2kliiIlDg6XCYE4ilQqlQRRE5xpkDiOlPB31AxomqPuPySpGdN6303vvl/StTck+uTTDPq8oyNdeH5BE8abNaGjArnlKpH4brLs1Ho5avlenRrLMeRqnEBXS2XlWsmhCKuNstaSyk++3Nx4D1BzOwKzp/Xqi7X9DUvQ4KB0zXWx/vlBpJ3mlHTVZYl6e7sX8rixBfWOjbV2w0D3QjC+8xmTx2r95kENDLAplAVaN1I5ZWKPvljXbxGOGJImT+iRGzXbtGUQHkYEdpo+TtW+6x1nt/Ri0VL3w4g0aZL0vfMS7bsPRj8c+gm9PSoUpPWbyFGjFNXMKb1au7Ffg0Vyr1Gm7nPO1TgBM6msdpSIa1YnTYFl+mvjieZbM2T6a/k9Nm+Wfn9NQau/jLTH7iVd/JNi+uXVjRfTX+17nemvtkyZ/mrL00Vj+qs902rTX93ayZtvifX5F9noxuGHlnTWGayd9KHP9FcfSvnKMP01H69qpZn+GsbQRCqHO5uykzbrQSrDks2ntoVUuvdZu1a6+t96tGGjtP9+Jf3wwmK6O2y3XUilfY8jlbZMkUpbnkilPU8XsVIq3ejkI4/FWrI0Wzs5ebJ0wXlFffMbjBD50kcqfUn5l0Mq/VnVKolUhjFEKj34VZsmWzkCy+6vHhA9i1hJpXu7Tz+N9IdrC+ofUHp+pTvHstsupNK+x5FKW6ZIpS1PpNKeZ6VU7jA6eViib5+ZqHdsc963U6MilfY9i1SGM0UqwxiaS+Vwo5ZhTW3d2kilXd9YSqVr1VtvR/rzvxfStS6nLkx0woLuEkuk0i43y5GQSlumSKUtT6TSnqeLOGfaeN1w8xYtXcbopAVhpNKC4vYxkMpwpkhlGEOkMoxfWhupNIC4NYS1VLqwq16O9B83Z4sqv3d+UYce3D1TlJBKu9xEKu1ZuohIpT1X1lTaMnUbv91xZ48+3rqz6xGHJTqL0ckgyEhlEL6qlZHKcKZIZRhDE6l0TShPEa2cFtpJ6ymHw4xUhiVhZe1mSKWLv2hJrAcfjuV2i/7RD4vaZ+/uEEuk0i43kUp7lkhlc5gilTZc3W7ibmfXpcvj9HgW1k7acHVRkEo7luVISGU4U6QyjKGZVIY1o71rI5V2/dcsqXQtvO3OWM88G6unR7ri0qJ22bnzxRKptMtNpNKeJVLZHKZIZThXNzp5862xVq/Odng7fl6sE07sZ+1kONo0AlJpBLIiDFIZzhSpDGOIVIbxS2sjlQYQt4ZoplS6X5r/elNBr74WpQdSX3l5UTOmd7ZYIpV2uYlU2rNEKpvDFKlsnGut0cnjjx7Hd33jWHeoiVQawtwaCqkMZ4pUhjFEKsP4IZUG/CpDNFMq3fu4reCvvb4g9yv01KnSVZcPatJE45tooXBIpX1nsFGPLVPWVNrydNGQysaYDh2dPPKIRGeenu3sWu2cysbehVqOAFJpnwdIZThTpDKMIVIZxg+pNOA3klLp3mvzZqVHjbgDq+fMKenKy4oaO8b4RlokHFJp3xFIpS1TpNKWJ1KZn6cbnXzokVjLVmRrJ6dOkS74blF77bltJgtSmZ/rcDWQSlueLhpSGc4UqQxjiFSG8UMqDfiNtFS691u/XvrdH3q0YaP0jb1K+umPiopj45tpgXBIpX0nIJW2TJFKW55IZT6eQ0cnj3Kjk2ckO/zQiFTm41qvNFJZj1D+15HK/MyG1kAqwxgilWH8kEoDfqMhle49P/000jV/LGhLv3Tgt0q68PtFZVsydM6FVNr3JVJpyxSptOWJVPrxdKOTbkfw5U/WHp2sjIRU+nH1LYVU+pLyL4dU+rOqVRKpDGOIVIbxQyoN+I2WVLr3ffe9SNf9uaAkkY49OtHZZyXGdzS64ZBKe/5IpS1TpNKWJ1JZn+d770e65fZsZ1f3Q+JRRyY64/QdRyeRyvosGy2BVDZKrnY9pDKcKVIZxrBhqSyfS+nz9pVnV/qUb7cy7P5q12PN3qinWktXvRzpppsLcqtnzjgt0XHzOkcskUq73CxHQiptmSKVtjyRyto8B9zaSTc66dZOug2NqqydHG4Eg+96u1xFKu1YliMhleFMkcowhg1LZeXbOsGsJo61/n1Yk1uvNl80dn0yGlLpWr9kWaz7H4zTX63dNFg3HbYTLqTSvheRSlumSKUtT6SyOk83OnnzrQWtWSPv0cnKSEx/tc1TpNKWp4uGVIYzRSrDGDZVKl3TukEskcqwJKysPVpS6dpw972xVqyM0w173MY9bgOfdr+QSvseRCptmSKVtjyRyu15utHJBx+KtcKtncw5OolU2udmOSJSac8WqQxnilSGMUQqw/iltZFKA4hbQ4ymVLom/O0/C3r5lSjd+e9XPy9q+vT2Fkuk0i43y5GQSlumSKUtT6RyG8933o10y20FrVmb/bujPdZO1uoNRipt8xSptOXpoiGV4UyRyjCGSGUYP6TSgF9liNGWSteWa68vpBv4TJwgXX5JUTNntq9YIpXGCSoJqbRlilTa8kQqJTc6+cCD2cwTd02bKp1/3vbnTualjlTmJTZ8eaTSlidSacMTqQzjaCKVrgnVprl2w9RXd++MVIYlYatJZX+/0h1hP/gw0uTJ0pWXDaYbOrTjhVTa9xpSacsUqbTl2e1SOXTt5DFHJzr9tERjesI4I5Vh/IbWRipteSKVNjyRyjCOZlJZFsvK5nT6rq/le0Uqw5Kw1aTStadSLN0U2CsvLWriRLv7HKlISKU9aaTSlilSacuzW6WyPDr55Mps7eS0adL3zy9q96/bzDRBKm3zFKm05YlU2vBEKsM4mkplWFPatzZSadd3rTD9tXw3lWI5Z3YpnQo7bpzdvY5EJKTSnjJSacsUqbTl2Y1S+fY7kW69Y9vOrlajk5U9g1Ta5ilSacsTqbThiVSGcUQqw/iltZFKA4hbQ7SSVLombemX/nxDQe//M0p3g/3BhUWN67W732ZHQirtCSOVtkyRSlue3SSV7oc/dxTUyqeztZNuVsn55ybacw+b0Umk0j43yxGRSnu2bNQTzhSpDGNoJpVu/WStq9OnwSKVYUlYWbvVpHKoWO62a0kX/6So3jYRS6TSLjfLkZBKW6ZIpS3PbpHKt96OdJsbndy6s+u8YxOdekr42slavcFIpW2eIpW2PF00pDKcKVIZxtBEKis35Kn1v8Oa2dq1kUq7/mlFqXR3534Rv/4vBf3zg0g771zSZT9rD7FEKu1yE6m0Z+kiIpX2XKdOHKPBYkkbNw/aBx/liP0D0v0PxHrq6easnUQqR6aDkUp7zkhlOFOkMoxhU6XSNa0bdoBFKsOSsNVHKsvta0exRCrtchOptGeJVDaHaadKpVs76c6dXLtOiiTNbfLoZGXvMFJpm6tIpS1PRipteCKVYRyRyjB+aW2k0gDi1hCtOlJZSywv+WlR41t48x6k0i43kUp7lkhlc5h2mlSWRyfLayetd3b16QWk0oeSfxmk0p+Vb0lGKn1J1S6HVIYxNJFK14TyiOTQkUlGKsM6qNtqt7pUuv5wI5bX/qmgjz6K5HaFveyS1hVLpNL+E8SaSlumTH+15emidZJUbjc6GUlzj2nu2slavYFU2uYpUmnL00VDKsOZIpVhDM2ksrIZlZv2dPomPYxUhiXg0NrtIJWuzZu3SNf9ufXFEqm0zU8XDam0ZYpU2vLsFKl0o5P33h/r6WeynV1nzCjp++cn+tpu9ju7+vQAUulDyb8MUunPyrckUulLqnY5pDKMYVOkMqxJ7Veb6a92fdYuUtkuYolU2uVmORJSacsUqbTl2QlS+eZb2c6u6drJSEp3dl2YqKfHnpVvRKTSl5RfOaTSj1OeUkhlHlrVyyKVYQyRyjB+aW2k0gDi1hDtJJXtIJZIpV1uIpX2LF1EpNKea7tOf3XnAt/nRiefbY3RycqeQSpt8xSptOXpoiGV4UyRyjCGDUvlcOdSDm1Sp0+BRSrDkrCydrtJZTWxvPRnRU2YYMckJBJSGUKvel1GKm2ZIpW2PF20dpRKNzp5y+0FrV/fOqOTSKV9bpYjIpX2bJHKcKZIZRjDhqWy8m1rbcbTDZv0OA5IZVgStrtUDhXLWTNLuvyS1hBLpNIuN8uRkEpbpkilLc92k0o3OunWTj7TgqOTSKV9biKVzWOKVIazRSrDGDZVKl3TukEskcqwJOwEqWxVsUQq7XITqbRn6SIilfZc22Wkcujo5Py5iU45eXTXTtbqDaa/2uYpI5W2PF00pDKcKVIZxhCpDOOX1kYqDSBuDdGO018r775yV9hWGLFEKu1yE6m0Z4lUNodpq0ulG528575Yzz7Xemsnkcrm5OTQqEilPWekMpwpUhnGEKkM44dUGvCrDNHuUunuxYnltdcV9MmnkUZbLJFK4wTlSBFzoIxUmiNt6TWVlaOTcSTNn5do4UmtOTpZ2TOMVNrmKVJpy5ORShueSGUYRxOpdE2oNs21G6a+MlIZloBDa3eCVLp76uuT/vinbWJ56cVFTZpoy8onGlLpQylfGdZU5uNVrzRSWY9Q/tdbcaQyHZ28t6Bnn4/SG3I/uH3/gkS77jI6507mpYpU5iU2fHmk0pYnUmnDE6kM42gmlWWxrGxOp+/6Wr5Xpr+GJWFl7U6RyqFiOX16SVdcOvJiiVTa5WY5ElJpyxSptOXporWaVL7+RqTb7sx2di2PTrq1k4WC/b03KyJSaUsWqbTliVTa8EQqwziaSmVYU9q3NlJp13edJJWtIJZIpV1uIpX2LF1EpNKea6tI5ebN0j33F/Rcm45OVvYMUmmbp0ilLU+k0oYnUhnGEakM45fWRioNIG4N0WlSWRbL6/5c0MefRJo5o6TLLhm5EUuk0i43kUp7lkhlc5i2glS+9o9It99V0IYN2T2esCDRqQuT5tzwCERFKm0hI5W2PJFKG55IZRjHIKksr5l0/xzu6vRpsEhlWBJW1u5EqSyLZXmNpZsKe9nFRU2ZbMetViSk0p4x019tmTJSacvTRRtNqdy0Sbr73oJeXNWeaydr9QZSaZunSKUtT6TShidSGcYxSCrD3rpzaiOVdn3ZqVI5VCynTZUuv3Sw6WKJVNrlZjkSUmnLFKm05TmaUvniS5Huvq8gJ5aFWFpwXKKTTmivtZNIpX0+VouIVNpz5kiRcKZIZRhDM6lk99ewjqB2RqCTpXI0xBKptP9kIZW2TJFKW56jIZXrN0i33l7QG29mo5M771zS976baKc57bGzq08PMFLpQ8m/DFLpz8q3JFLpS6p2OaQyjKGJVA53dEg3HCvCSGVYElbW7nSpdPe6qU9yayw/+SRKH74uujDRtGnNefhCKu1ysxwJqbRlilTa8hxpqXz62Vj3PxCn5/O66/RTEy2Y375rJ2v1BlJpm6dIpS1PFw2pDGeKVIYxRCrD+KW1kUoDiFtDdINUulutPMdy8iTpkp8WNWuWvVgilXa5iVTas3QRkUp7riOxpnLN2mx08u13stHJPXYv6YLzErk14514IZW2vYpU2vJEKm14IpVhHJHKMH5IpQG/yhDdIpXunt12+3+5saD3/xlpwvhMLHfayfaBDKk0TlB3aPuUXq3rG1D/QOeNxtjTqh8RqazPKG+JZkql+wu1bHmshx+NNTAg9Y6VTj8t0VFHJsr0sjMvpNK2X5FKW55IpQ1PpDKMo4lUuiawpjKsI6idEegmqXT32z8g3fi3gt56O1Jvr/TTHxX19a/ZiSVSaf/JQiptmSKVtjxdtGZJ5WefR7rltlgffJjp497fLOn884pysy06/UIqbXsYqbTliVTa8EQqwziaSWVZLCub0+lHiZTvlemvYUlYWbvbpLJ873+9qaBXXo00ebJ03jlF7buPjVgilXa5WY6EVNoyRSpteTZLKh9flI1Oumv8eOnbZxR16CE2f6fsCdhHRCptmSKVtjyRShueSGUYR1OpDGtK+9ZGKu36rlul0hF065OefT4bATjrjETzjg2fXolU2uUmUmnP0kVEKu25Wo5UulHJv98W6/PPs79NhxxcSoVywgT7drdyRKTStneQSlueSKUNT6QyjCNSGcYvrY1UGkDcGqKbpdIheGJxrIcfieV+/z/yiETfOTtRHLBQCam0y02k0p4lUtkcphZSOViUHnk01tJlsZKS0imu533HbhZFc+68eVGRSlu2SKUtT6TShidSGcbRVCrdusrKi+mvYZ3TjbW7XSpdn7/8SqSbby1ocFDaa8+SfvSDosaObSwbkMrGuA1Xi+mvtkwZqbTl6aKFSqXbPOzmW2N9+WX2i9aRhyc684wk3ZSnWy+k0rbnkUpbnkilDU+kMoyjmVSyUU9YR1A7I4BUZhw+/CjSn/+9oE2bpNmzS/rpRUVNnZo/S5DK/Mzq1UAq6xHK9zpSmY+XT+lGpdJtHPbAg7FWPpXNlpg2Vfre+cX0uJBuv5BK2wxAKm15IpU2PJHKMI4mUllNKMvNGu61sKa3Tm2mv9r1BVK5jeXatdKfbyzos8+idP2S2xl2113yPdwhlXa5WY6EVNoyRSptebpojUjlG29Guu3Ogtatk6JI6ZruUxYmGtNj3752jIhU2vYaUmnLE6m04YlUhnFEKsP4pbWRSgOIW0Mglduz7O+X/vafBbkHvp4e6fvnF/WtA/zFEqm0y02k0p6li4hU2nPNI5V9m6V77ivo+Reyqa6zZ5V0wXcT7bar/98Z+ztovYhIpW2fIJW2PJFKG55IZRhHpDKMH1JpwK8yBFK5I9BSSbrj7lhPPxOnh4u70YMTFvjtDItUGieoJEYqbZkilbY8XTRfqVz1cqS77i1o40apEEvHL0h04glJ+r+5tieAVNpmBFJpyxOptOGJVIZxNJFK1wTWVIZ1BLUzAkhl7UxY/mSs++7PdmI8+MCSLji/WPfhD6m0/2QhlbZMkUpbnj5S6STy1jsK+sfr2ejkzjuX9F8uSNJRSq7qBJBK28xAKm15IpU2PJHKMI5mUlkWy8rmsPtrWOd0Y22kcvhed9Ng3XRYNy3WbZ5x0Q+KGj+udh2k0v5ThFTaMkUqbXnWk8pnnot13wOxNm9Wul5y4cmJ5s9N0nWUXLUJIJW22YFU2vJEKm14IpVhHE2lMqwp7VubNZV2fYdU1mfpNu750w0FrVsvTZ9e0sU/TtJ/VruQyvo885ZAKvMSG748UmnLs5ZUrlkr3Xp7QW+/k9mj+1HqgvNq/+2wb1V7R0QqbfsPqbTliVTa8EQqwzgilWH80tpIpQHErSGQSj+WGzZKN9xYSI8ecSOVbsSy2rb/SKUfzzylkMo8tOqXRSrrM8pbonJNpfu5acWTsR56OJY7MqS3Vzr91ERHH+m3Ljvve3dqeaTStmeRSlueSKUNT6QyjGPDUunWUPperToN1ue4k1r3WXlPSKVvJtQvh1TWZ1QuMTgo3XxrQS+/EqVrK90aS7fWsvJCKv15+pZEKn1J+ZVDKv045SlVlsr3Pizq5ltiffBhNjq59zdLOv+8oiZPyhONso4AUmmbB0ilLU+k0oYnUhnGsWGpDHvb0a1dKYr1hNdHPJFKu/5EKvOzfPDhWIuWZNs1ul1hT124bQQCqczPs14NpLIeoXyvI5X5ePmUnjx+jB58tKQHHpYGi0rPuf32mUUdchAb8fjwq1YGqWyUXPV6SKUtT6TShidSGcaxK6WyjMxHGH3KIJVhSVhZG6lsjOVzL0S6/Y6CionScyzdeZbuXEuksjGew9VCKm2ZIpW2PD/5NNKttxX04cdZXDd74eyziqlYcjVOAKlsnF21mkilLU+k0oYnUhnG0VQqyyOA5dE/HyELa35YbZ/2VZv+OnR0E6kM6wek0obfu+9FuvFvBbnDzHfdpaSf/qiomdMKGtdb0Jfr+23ehCicU2mcA0ilDdBiUXrksVhLlsVKEmnKZOm75xbTKa9c4QSQynCGlRGQSlueSKUNT6QyjKOZVJYFbaio+Yhb2C00XrvRtg2tt5oH9sY7YUjN6ZPGaM3GAZV4DmqI6erV0h+uj+T+OW2a9PNLI+2+W6wNfYMNxaPSjgSmTBijTVsGNVgkSS3yoxBHmjS+R2s3DliE68oY770v/e3mSJ9/ofRokPnHRPru2ZFKcbEreTTjpmdMHiu+6+3IjhtTUBxLm7aQo1ZU3VrqDX0D6YwlrsYIuM85V+METKSyUrJGUyqH2zyo2tpJK6nc3M8fxcZTcPuavWPdGYyJSuKBvVGmm/qkq69L9Obb2U6Pv7q8oG/sCc9GeQ6tN7Yn1mBSUpLA1IJpHEXq6YnUP8CTUF6e7rza2+8p6YmlpfSHuBnTpZ/9MNb++8RKSiUV+eEjL9Ka5ceNLYjvejOcKhQiuc/+wCCfeyuqvWMK6h9MVOJX+YaRus85V+MEOkoq82Kwkkqmv+YlX7s8ayrtWN5ye0HPPR9p4gTp+AXZAedc4QRYUxnOsDIC018b4/nGm5Fuv7Ogteuy+sfNS7Tw5ERjeqTKI0Uai06toQSY/mqbE0x/teXpos2ZNk6r129hFk0AWqa/BsCTZCKVrgnVpr82Km1ht+Rfu1b7hht5rbzX8jshlf7M65VEKusRyvf60qUF3fdQdpyA28DHHSfQy+yOfBCHlEYqg/DtUBmpzM/z1tsLevb57HM9e5b7XCf62m7bRs6RyvxM69VAKusRyvc6UpmPl09ppNKH0vBlkMowhmZSWZatyubUO64jrOmN1663+U61KbzD3RdS2XhfDK2JVNqxdJHc7q9vvBnruhtK6cHnM2aUdNGFiebMYepmo6SRykbJVa+HVPrzXLEy1qOPxXJT3N218KREJ52w4wwEpNKfqW9JpNKXlF85pNKPU55SSGUeWtXLIpVhDE2lMqwp7VsbqbTrO6TSjmVZKt3ur6+9NaAb/lrQmjVKRyrP+05RBx2IWDZCG6lshFrtOkhlfZ7vvBvp7ntjueNC3LXH7iWde06SjlJWu5DK+kzzlkAq8xIbvjxSacvTRUMqw5kilWEMkcowfmltpNIA4tYQSKUdy0qpdEeK9PVJf72pIPeA6i53EPq55xQ1lumwuaAjlblw1S2MVNZGtG6ddO8DBa16OfvMTpoknXV6UQcfNPwPQkhl3bTLXQCpzI1s2ApIpS1PpNKGJ1IZxtFEKoeeTxnWpParjVTa9RlSacdyqFS6/+82LHXT555YHKe7RbpjR37wX4rpuZZcfgSQSj9OvqWQyh1JDQ4q/YwuWRprYFDq6ZEWzE90/HGJxoypTxaprM8obwmkMi+x4csjlbY8kUobnkhlGEcTqSw3oXKtYquupwzDVb02UmlHFam0Y1lNKsvR330v0k03F7R+g1SIle4aueC4RNl4CNdwBJBK2/xAKrfn+eKqSA88uG1XV7fB1pmnFzVtqj93pNKflW9JpNKXlF85pNKPU55STH/NQ6t6WaQyjKGpVFY2pZsEE6kMS8LK2kilHcvhpNK91rdZuu2Ogl55NVPJvfYs6b98r6hJE23b0GnRkErbHkUqM54ffxLprntivfd+9nmcMztbN7n71/PPIkAqbXPURUMqbZkilbY8078ZHCkSDBWpDEOIVIbxS2sjlQYQt4ZAKu1Y1pPK8jutfDrWffdn0+wmTJAuOK+offfJ/yBr2/LWjYZU2vZNt0vlpk3SQ4/EevrZbEr6hPHZzIGjj0wUNTh1AKm0zVGk0p4nUmnPFKkMZ4pUhjE0lcpuGp2sxI5UhiVhZW2k0o6lr1S6cp9/EelvN8X69LPsKXbuMYlOPy1RT8G2PZ0QDam07cVulcokkdIjQh6PtXmzFEfS0UclOmVhonG9YYyRyjB+1WozUmnLFKm05emiIZXhTJHKMIYmUslGPVsPDQvrC2pLQipt08CdU+mOFHG7v9a7BovSAw/GWv5knBZ10+9+cGGiWTMZtaxkh1TWy6R8r3ejVL71dqQ77471xersR5w99yjp3LMTzapxREg+ohJSmZdY/fJIZX1GeUoglXlo+ZVFKv04DVcKqQxjaCKVYU1o/9qMVNr1IVJpx9JFyiOV5Xf+x+uRbrm9IDctz+00+e0zEh15xI4HrNu2tH2iIZW2fdVNUvnll5HuuT/Wa//IZHL6NLcJT6ID9rf94QaptM1RFw2ptGWKVNryTH8IZk1lMFSkMgwhUhnGL62NVBpA3BoCqbRj2ahUunobNkr/+feC3n6YLuxoAAAaxklEQVQne/h1D73nn1cMnpZne3ejEw2ptOXeDVLZPyA9/kSspctjFYvS2DHSCccnmj+vOVPMkUrbHEUq7XkilfZMkcpwpkhlGEOkMowfUmnArzIEUmkLtJGRynIL3NiJOyfv4UdiFRNp6hTpwu8X9fWv2Y6q2N5x86MhlbaMO1kq3Sfl+ecjPfhwdnyP+4nmkINLOv20oiZPsuVYGQ2ptGfLSKUtU6TSlqeLhlSGM0UqwxgilWH8kEoDfkilMcSKcCFSWQ7z4UfuTMtYq7+M0s1ETjwh0UknNL4zZfPudmQiI5W2nDtVKt3n5o67Yrl/umvnnbIjQr62W/N/lEEqbXPURUMqbZkilbY8kUobnkhlGEekMowfUmnAD6k0hmgslS7cwIB05z0FPfd89oDsjhw595yipkxuXttbNTJSadsznSaVGzZIDzxU0HMvZJ8Vd+7rqQsTHXH4yK1LRiptcxSptOeJVNozZaQynClSGcYQqQzjh1Qa8EMqjSE2QSrLIV98KdIddxe0ZUu2ic9ppyTp8SPddCGVtr3dKVI5OCg9/2Kse+6L0x9h3HXcvGxUvzfwiJC8xJHKvMTql2eksj6jPCWQyjy0/MoilX6chiuFVIYxRCrD+CGVBvyQSmOITZRKF3rNmki33RnLHYvgrt2/7jbxSTRzRvOn9TWPlH9kpNKflU/JTpDKp5/Jzptctz674/32Lems0xPNGKXPBFLpk3n5yiCV+XjVK41U1iOU/3WkMj+zoTWQyjCGSGUYP6TSgB9SaQyxyVJZDv/sc7HufSA7uN1dZ5+V6NijO3/UEqm0zdd2lsp33s3WTX7+RfYDyy47l3T6qYm++Y3R/YEFqbTNURcNqbRlilTa8nTRkMpwpkhlGEOkMowfUmnAD6k0hjhCUunexh09ctc9Bb38SvZQPW2qdMZpRR34rdF9qG4eUQmptKXbjlK56pUoPSLk40+yvJ85s6RTTkp00IGtkfdIpW2OIpX2PJFKe6ZIZThTpDKMIVIZxg+pNOCHVBpDHEGpLL/VG29G6Vqy8ojNnnuUdM63E82Z3RoP2ZaEkUpLmlI7SaXbfOfxRbG+2Doy6TaqOunEREcd0Voj9EilbY4ilfY8kUp7pkhlOFOkMowhUhnGD6k04IdUGkMcBal0b5mUpCdXxnr0sVh9m6Uoko48PEl3vpwwoXn3ONKRkUpb4q0ulUkiPfd8rCcWR+mxOu6aPq2kE48v6bBDE8WxLQ+LaEilBcXtYzD91ZYpUmnL00VDKsOZIpVhDJHKMH5IpQE/pNIY4ihJZflt+/qkRx6LtfKpOBXNcb3ZaI7bJbYVH8Dz0kcq8xIbvnyrSuVgUXIb8CxeGmvt2uweZkzPZPJQJ5OZX7bkhVTadwtSacsUqbTliVTa8EQqwzgilWH8kEoDfkilMcRRlsry23/+uTt+JJbbzMRdbt2Z2xHTnXHZzhdSadt7rSaVA4PZiPuSZbHcmZNp7s5wMpnokENKLS2T5Z5BKm1z1EVDKm2ZIpW2PJFKG55IZRhHpDKMH1JpwA+pNIbYIlJZbsarr0W678FYq1dncvmNvUr6ztntewQJUmmbr60ilVv6peUrYi1bEWvTpq0yObOkk5xMHlxKp3O3y4VU2vcUUmnLFKm05YlU2vBEKsM4IpVh/JBKA35IpTHEFpNK15xiIi1bHqebnGzZonQarDt+5OSTknR6bDtdSKVtb422VLojcZYuj7X8yW3H48yalcnkwQe1l0yWewaptM1RFw2ptGWKVNryRCpteCKVYRyRyjB+SKUBP6TSGGILSmW5SW4E6MGHYz3zXKxSSekGPqecnO2e2S4jQUilbb6OllRu3CQtWRrryadi9fdn9zR7dkknnZDooG+1p0wilba5WRkNqbRli1Ta8kQqbXgilWEckcowfkilAT+k0hhiC0tluWnufL+77on13vvZnEJ39Ig7gsQdRdLqF1Jp20MjLZXrN0iLFsfpJjxu/WSaf3MymXTnq7bRLNeaHcFIpW2OumhIpS1TpNKWJ1JpwxOpDOOIVIbxQyoN+CGVxhDbQCrLTVz1cqT7HyxozdbdNQ85qJTuFDtrZuvKJVJpm68jJZVr1kR6fHGUymT52qlCJm3vanSjIZX2/JFKW6ZIpS1PpNKGJ1IZxhGpDOOHVBrwQyqNIbaRVJab6tZautGj/oHs3xxxeKKFJyVyh8u32oVU2vZIs6Xy8y8iLV4S6dXXYm3qy9q+004lLTwx0QH7t+6PFyGUkcoQetXrIpW2TJFKW55IpQ1PpDKMI1IZxg+pNOCHVBpDbEOpdE126y2dXLrdN8uXE0s3ejljRus8/COVtvnaLKn84MNITyyO9cqr2ya07rxzJpP779c6+WRLM4uGVNpTRSptmSKVtjyRShueSGUYR6QyjB9SacAPqTSG2KZSWW72uvXSo4/FevrZbXLpzrZ0u8Xus/foywBSaZuvllI5MCC9uCqWm1b99juRBreumTzowFK6GZQ7zqYbLqTSvpeRSlumSKUtT6TShidSGcYRqQzjh1Qa8EMqjSG2uVSWm792rbRiZaxnnt02bdEdQj9vbkmHHZpo7JjmcRsuMlJpy91CKt99L9Izz0VatWrbFOppU6Ujj0jS/06aaNvmVo+GVNr3EFJpyxSptOWJVNrwRCrDOCKVYfyQSgN+SKUxxA6RyvJtuNGmF1505whGcrvGuqt3rHT4YYnmHVvS9OkjO/qEVNrma6NSuXGj9Ozz7keHSG7dpLt6epSukzzisETf+EZn7OTaCG2kshFqw9dBKm2ZIpW2PJFKG55IZRhHpDKMH1JpwA+pNIbYYVJZSeedd6N09NKtk0sSpcc/7L13SXOPSdJ/jsRxEEilbb7mkcqkJP3jH25UMtY/Xs9ywF277lLSEYeXdMjBicb12ravHaMhlfa9hlTaMkUqbXkilTY8kcowjkhlGD+k0oAfUmkMsYOlsnxr69dnU2OfeiZON/hx18yZbt2lk4vmTo1FKm3z1Ucq3UikG5F87vlYGzZm7z9hvHToIUkqk+5oEK5tBJBK+2xAKm2ZIpW2PJFKG55IZRhHpDKMH1JpwA+pNIbYBVJZvsXBovTi1qmxH308MlNjkUrbfK0llf390kur3IZNkd7/Z9a3USTt/c3shwO3g2th215Oto1q82hIpX0HIpW2TJFKW55IpQ1PpDKMI1IZxg+pNOCHVBpD7CKprCTnNmtxo5cvrdo2CfZbB5Q0f+7/39699rpR3AEcHucCoUBzgwBqgZSrSkpB/QR8FD4aH4W3vaQSCF6U5ITSCqoSSMIlIiEXV3McF8exPbMzfyc+9nOkKDrxznr32fFxfmfX9t300otxZ7JEZex8nY/Kf/17tP/urX87fyjduvfurfl1s396d7z/OtpN/OzSWJH+tYnKfsP5NYjKWFNRGespKmM8RWWfo6js8xOVAX6iMhhxR6NyutvTS2PP//1Qun7v0tgnjqX0h3N30x/fHqeXX+oLTFEZO19zVH7yyZF0/uM7aW9v9P+QzG+6kz8KJL/pztmX+45Z7BZv/tpEZfwxEpWxpqIy1lNUxniKyj5HUdnnJyoD/ERlMOKOR+Ws5kcfj9Jfzx9K+ezX9Ou3vxmnF54f719Gmd8hNL+T7JAvUTlEa/Gy+TMkL+5N/kwvW54umT9LMsf/ubfuDj42/Vu2HWsQlfHHUVTGmorKWE9RGeMpKvscRWWfn6gM8BOVwYii8gHQ/349Sn/+yyh9/MmhlF+rN/uVz1zmwHz1lXHKwVn6EpUloQdvv3ptlC5cnETk3qVRunXr/mVeOTtKb755J7197m566qnh6zfifgFRGT8jRGWsqaiM9RSVMZ6iss9RVPb5icoAP1EZjCgql4LmN/b5572zZBf2Runy5fs/hOTJX6X06qvj9Pprd9Prr43332F0/ktUludr/mzRfDYyh2R2/vbe50hORz79dH7Dnbvp9VfH6fdvjNLzzx5Nl6/dLK/YElUCorKKadBConIQV3FhUVkkGrzAmRPH0pUfbqbbd8q/HB288h0ZICr7DrSo7PMTlQF+ojIYUVRWg+bXX3528dB+/Fy6NEo3Zrom5+YLL+TAnJzJfPHFcTo0SklULubNgZ4DMp+NzJ8nmsNy+nX4cNp/LWt2zCH53HO//Ken5iNFqg+oBfcFRGX8RBCVsaaiMtYzr01U9puKyj5DUdnnJyoD/ERlMKKobAbN7yCbL8/MkfnlV/efxXz88bR/iew7bx1O77x7O/18627z/WzDwOvXU/o6h+TFUfro40Pphx/v36tnTv9yWXF+neTRo4v3WlTGzwZRGW8qKmNNRWWsp6iM8RSVfY6iss9PVAb4icpgRFEZAvrTTyntfT5Kn312KP3jwijl72e/8kdbvPTS5N1k8+cmHj0ScrcbtZL87rn50tX858rVlC5/M0pHDqf05VcpfXvl/ujO+3/27OTM7huvj9Opk3WXYInK+EMuKuNNRWWsqaiM9RSVMZ6iss9RVPb5icoAP1EZjCgq1wL61X8ml3Z+8cXhdGFvcTAdO5bS6VPjdOJE2o+q/Pfs92vZsM6V5jfNyWccczReuTLaD8erV1P6+utRujn3pkazd3XieEpnzkzeSfd3Z8cpn41s+RKVLWqrx4jKeFNRGWsqKmM9RWWMp6jscxSVfX6iMsBPVAYjisr1gaZfXlO59/l4/6NK8p/Ll1P6Zu7NaBZtxMkT43TyZEonT+YzeZO/T94L0CcWvClQ9I5c+nyUchx/++3kTGPe5h/nLludv88cjXmb8+Wsp0+ldPr0OD3//Dg9tuRy1qHbLCqHipWXF5Vlo6FLiMqhYquXF5WxnqIyxlNU9jmKyj4/URngJyqDEUXl+kBnonLRayq//z6l/PEZV65Ozvblv69dm5wB/PH66s06+3Lbmb5Va/3pRkrffTdKN26svu98NvXUqZTOPDsJyGefyd+P0/Ffr5Vyf+WiMt5YVMabispYU1EZ6ykqYzxFZZ+jqOzzE5UBfqIyGFFUrg+0EJWr7vjW7ZSuzsRmjs5JgKZ07eoo5dvX9XXkSErHf/3L5binT0/OPOaQzEH5KL9EZby+qIw3FZWxpqIy1lNUxniKyj5HUdnnJyoD/ERlMKKoXB9oR1SWNurnWyndvJHSjZuTM4uzH8lRGrvs9sceS+nE8XF68snWNax/nKiMNxaV8aaiMtZUVMZ6isoYT1HZ5ygq+/xEZYCfqAxGFJXrA11jVK51ozd45aIy/uCIynhTURlrKipjPUVljKeo7HMUlX1+ojLAT1QGI4rK9YGKynBbURlOmkRlvKmojDUVlbGeojLGU1T2OYrKPj9RGeAnKoMRReX6QEVluK2oDCcVlfGkSVTGoorKWE9RGeMpKvscRWWfn6gM8BOVwYiicn2gojLcVlSGk4rKeFJRGWwqKoNBU0pnThxLV364mW7febRvvha/Zw9vjaKyz1pU9vmJygA/URmMKCrXByoqw21FZTipqIwnFZXBpqIyGFRUhoCKyj5GUdnnJyoD/ERlMKKoXB+oqAy3FZXhpKIynlRUBpuKymBQURkCKir7GEVln5+oDPATlcGIonJ9oKIy3FZUhpOKynhSURlsKiqDQUVlCKio7GMUlX1+ojLAT1QGI4rK9YGKynBbURlOKirjSUVlsKmoDAYVlSGgorKPUVT2+YnKAD9RGYwoKtcHKirDbUVlOKmojCcVlcGmojIYVFSGgIrKPkZR2ecnKgP8RGUwoqhcH6ioDLcVleGkojKeVFQGm4rKYFBRGQIqKvsYRWWfn6gM8BOVwYiicn2gojLcVlSGk4rKeFJRGWwqKoNBRWUIqKjsYxSVfX6iMsBPVAYjisr1gYrKcFtRGU4qKuNJRWWwqagMBhWVIaCiso9RVPb5GU2AAAECBAgQIECAAIGdFhCVO3347TwBAgQIECBAgAABAgT6BERln5/RBAgQIECAAAECBAgQ2GkBUbnTh9/OEyBAgAABAgQIECBAoE9AVDb6nXvv/ftGfvrhB41r2t1hJcPS7bsrV97zbDc/J3mW3RYtMevGtM1wOqo0B0u39937do1e9BjPe1gyLN2+XUr1e8Oz3qp2yWWms+M9V9VqTpZbZeq5apilpeMFRGWD6bIfgsKyHrNkWLq9/p52b8npE8vsfOTZNg9KT+CLItPPgcXWpTlYur3tCG7fqNJ/HFfNScYPzgee8Y+RVabzQZm/91xVPgYlU89VZUNLrF9AVDYYe2JuQJsbUjIs3d6/Bdu5hqnbvB/P4ce79Ft2psNMS16l24fd2/YvXes1u1ztmO3XWxyXNb8k4lk/O2pCx3NVvWdesuUx3DJm2FZZmsBEQFQ2zAQP0Aa0iiGerCuQViyyys+cHW47+5vh6Wi/UR/uOB1RmoOl29vveTtH1nr5uVp3/Eu/RFo0j2uPQd0WbN9Sy0w9V7Uf62Vzbn6NnqvajY1sFxCVDXaeSBrQCkP8trLPtORnzg73LZmVbh9+j9s/Yj7U/cen/ZjXzj9RWWdcE5Wln7P5nmrWU7dFB3+pmjnKdNhxrjGdn4e1Y4ZtiaUJPCggKhtmhQdoA9qSIdP/ZA697ChuC7ZjTYvOqk33LNuas8OPc8msdPvwe9zuESWv0u3brTN872q9RGWd7aoY9DxVZzi/VO1ZNc9V9b4e9/VWlnz4AqKywbz2Qd2w6p0aUnoSrwnNnQIbsLN++zsAa8UvPLzpSb/jdA2ln5ul2+O2ZDvWVOslKuuO97LnI89TdX6Llqo5a+u5apivx/0wL0s/XAFR2eBd+6BuWPXODCk92TDumwqeqPv88ujSHCzd3r8F27WGklfp9u3S6N+bWi9RWWdd6zm7tpYxdVuzHUuVnucX/ZxluvrY1/p43G/HY+ig7YWobDxi08thpsN9jMAwyHm/RY6Mh5nW/GdndhlztuxbmoOl28v3sFtLlLxKt++W1uK9XfSzc/61qase54zvd13l6Xmq7RFXmqOeq4a7lkxLj+vS7cO3yAgCDwqISrOCAAECBAgQIECAAAECBJoFRGUznYEECBAgQIAAAQIECBAgICrNAQIECBAgQIAAAQIECBBoFhCVzXQGEiBAgAABAgQIECBAgICoNAcIECBAgAABAgQIECBAoFlAVDbTGUiAAAECBAgQIECAAAECotIcIECAAAECBAgQIECAAIFmAVHZTGcgAQIECBAgQIAAAQIECIhKc4AAAQIECBAgQIAAAQIEmgVEZTOdgQQIECBAgAABAgQIECAgKs0BAgQIECBAgAABAgQIEGgWEJXNdAYSIECAAAECBAgQIECAgKg0BwgQIECAAAECBAgQIECgWUBUNtMZSIAAAQIECBAgQIAAAQKi0hwgQIAAAQIECBAgQIAAgWYBUdlMZyABAgQIECBAgAABAgQIiEpzgAABAgQOhMC5995Pn374wSPb1nz/s1+rtiV6W4fc9yMDcscECBAgsLMConJnD70dJ0CAwOYKLIqyqFBrXc+QcUOWHXoU1rnuodtieQIECBAgkAVEpXlAgAABAhsnICqXHxJRuXHT1QYRIEBg5wVE5c5PAQAECBDYLIH5Sz3z1uVLTacxVXMp6HSZ+UtUl617KjB7+6Kxyy55La03r3/ZNi267+m/Lbo/UblZ89XWECBAgIAzleYAAQIECGygwLIzldPAnN3k+WVnvx9yxnPVeqZRWBt5Edu0LB5F5QZOWJtEgACBHRdwpnLHJ4DdJ0CAwCYKtMZgzbjaKCtFZm1olrZpaDzWbv8mHlfbRIAAAQLbKSAqt/O42isCBAgcaIFSiC07U7noMtT5s5urIm4ebfbM5Lq2SVQe6Klq4wkQIEDAG/WYAwQIECCwiQI9AVf62JHada/zTOWyKO759008jraJAAECBHZDwJnK3TjO9pIAAQIHSqA2/PJOlV5DOb/jtesWlQdqythYAgQIEHiEAqLyEeK7awIECBBYLFAbfvNR2fL9sjH530uXv7aOLQXrqneK9ZpKjxoCBAgQ2DQBUblpR8T2ECBAgMC+wOzrI2c/UmSeZ9U7xc6H4XTs/Lpr7m9VzNVs66L7nN2XmnUsiljThQABAgQIPGoBUfmoj4D7J0CAAIEDIfCwzxAOfQOfA4FoIwkQIEBgKwVE5VYeVjtFgAABAtEC64zK0uWw82c0S29GFL3v1keAAAECBFYJiErzgwABAgQIVAjMf1xJdNitujx23fddsfsWIUCAAAECSwVEpclBgAABAgQIECBAgAABAs0CorKZzkACBAgQIECAAAECBAgQEJXmAAECBAgQIECAAAECBAg0C4jKZjoDCRAgQIAAAQIECBAgQEBUmgMECBAgQIAAAQIECBAg0CwgKpvpDCRAgAABAgQIECBAgAABUWkOECBAgAABAgQIECBAgECzgKhspjOQAAECBAgQIECAAAECBESlOUCAAAECBAgQIECAAAECzQKispnOQAIECBAgQIAAAQIECBAQleYAAQIECBAgQIAAAQIECDQLiMpmOgMJECBAgAABAgQIECBAQFSaAwQIECBAgAABAgQIECDQLCAqm+kMJECAAAECBAgQIECAAAFRaQ4QIECAAAECBAgQIECAQLOAqGymM5AAAQIECBAgQIAAAQIERKU5QIAAAQIECBAgQIAAAQLNAqKymc5AAgQIECBAgAABAgQIEBCV5gABAgQIECBAgAABAgQINAuIymY6AwkQIECAAAECBAgQIEBAVJoDBAgQIECAAAECBAgQINAsICqb6QwkQIAAAQIECBAgQIAAAVFpDhAgQIAAAQIECBAgQIBAs4CobKYzkAABAgQIECBAgAABAgREpTlAgAABAgQIECBAgAABAs0CorKZzkACBAgQIECAAAECBAgQEJXmAAECBAgQIECAAAECBAg0C4jKZjoDCRAgQIAAAQIECBAgQEBUmgMECBAgQIAAAQIECBAg0CwgKpvpDCRAgAABAgQIECBAgAABUWkOECBAgAABAgQIECBAgECzgKhspjOQAAECBAgQIECAAAECBESlOUCAAAECBAgQIECAAAECzQKispnOQAIECBAgQIAAAQIECBAQleYAAQIECBAgQIAAAQIECDQLiMpmOgMJECBAgAABAgQIECBAQFSaAwQIECBAgAABAgQIECDQLPA/razNTRIYWCYAAAAASUVORK5CYII=",
      "text/html": [
       "<div>                            <div id=\"b30a78a9-52d1-4444-948a-64657b456176\" class=\"plotly-graph-div\" style=\"height:525px; width:100%;\"></div>            <script type=\"text/javascript\">                require([\"plotly\"], function(Plotly) {                    window.PLOTLYENV=window.PLOTLYENV || {};                                    if (document.getElementById(\"b30a78a9-52d1-4444-948a-64657b456176\")) {                    Plotly.newPlot(                        \"b30a78a9-52d1-4444-948a-64657b456176\",                        [{\"hovertemplate\": \"theta[deg]=%{x}<br>velocidad seguidor[m/s]=%{y}<extra></extra>\", \"legendgroup\": \"\", \"line\": {\"color\": \"#636efa\", \"dash\": \"solid\"}, \"mode\": \"lines\", \"name\": \"\", \"orientation\": \"v\", \"showlegend\": false, \"type\": \"scatter\", \"x\": [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49, 50, 51, 52, 53, 54, 55, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 74, 75, 76, 77, 78, 79, 80, 81, 82, 83, 84, 85, 86, 87, 88, 89, 90, 91, 92, 93, 94, 95, 96, 97, 98, 99, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 113, 114, 115, 116, 117, 118, 119, 120, 121, 122, 123, 124, 125, 126, 127, 128, 129, 130, 131, 132, 133, 134, 135, 136, 137, 138, 139, 140, 141, 142, 143, 144, 145, 146, 147, 148, 149, 150, 151, 152, 153, 154, 155, 156, 157, 158, 159, 160, 161, 162, 163, 164, 165, 166, 167, 168, 169, 170, 171, 172, 173, 174, 175, 176, 177, 178, 179], \"xaxis\": \"x\", \"y\": [-0.0, -0.043861011260566435, -0.08769864096658024, -0.13148951545701806, -0.17521027687987684, -0.2188375911516166, -0.26234815598260086, -0.30571870899066267, -0.34892603592503096, -0.3919469790229788, -0.4347584455217014, -0.477337416348091, -0.5196609550092415, -0.561706216706688, -0.6034504576975545, -0.6448710449259286, -0.6859454659479292, -0.7266513391740272, -0.7669664244522462, -0.8068686340158893, -0.8463360438193748, -0.8853469052856456, -0.9238796574883898, -0.9619129397919767, -0.9994256049715683, -1.036396732835257, -1.072805644369323, -1.1086319164267675, -1.1438553969781287, -1.178456220942215, -1.2124148266127832, -1.245711972695297, -1.2783287559657228, -1.310246629560837, -1.34144742190668, -1.3719133562886066, -1.4016270710628156, -1.4305716405052658, -1.458730596289513, -1.486087949580172, -1.512628213723454, -1.538336427510528, -1.5631981789832718, -1.5871996297453874, -1.6103275397347803, -1.6325692924056217, -1.6539129202606306, -1.674347130665844, -1.6938613318715394, -1.7124456591541122, -1.730091000984605, -1.7467890251203273, -1.7625322045066998, -1.7773138428671753, -1.791128099849927, -1.8039700155910992, -1.8158355345459145, -1.8267215284309215, -1.8366258181133512, -1.8455471942770514, -1.8534854366889408, -1.86044133188557, -1.8664166890963123, -1.8714143542181327, -1.8754382216569334, -1.8784932438523134, -1.8805854383063263, -1.8817218919426104, -1.8819107626301796, -1.8811612777162905, -1.8794837294251745, -1.8768894669940626, -1.873390885434803, -1.8690014108284283, -1.8637354820811682, -1.8576085290934437, -1.8506369473182347, -1.842838068711509, -1.834230129105031, -1.8248322320604027, -1.8146643092923709, -1.8037470777788804, -1.792101993704628, -1.7797512034136862, -1.7667174915745745, -1.7530242267876586, -1.738695304889502, -1.723755090231397, -1.7082283552294206, -1.6921402185006744, -1.6755160819145563, -1.6583815668987985, -1.6407624503473461, -1.6226846004808826, -1.6041739130108101, -1.585256247953813, -1.565957367436801, -1.5463028748211918, -1.5263181554613134, -1.50602831939443, -1.4854581462398149, -1.4646320325617004, -1.4435739419262283, -1.4223073578560705, -1.400855239858558, -1.3792399826744361, -1.357483378865059, -1.3356065848264538, -1.3136300902895237, -1.2915736913371367, -1.2694564669412778, -1.2472967589971333, -1.2251121558061793, -1.2029194789373208, -1.1807347733740154, -1.1585733008362864, -1.1364495361496871, -1.1143771665186701, -1.092369093549444, -1.0704374378573445, -1.0485935460858078, -1.0268480001583076, -1.0052106285808766, -0.9836905196110238, -0.9622960361088417, -0.941034831887682, -0.9199138693848784, -0.8989394384773713, -0.8781171762726441, -0.8574520877118825, -0.8369485668296511, -0.816610418522365, -0.7964408806863814, -0.776442646595476, -0.7566178873966012, -0.736968274612174, -0.7174950025464384, -0.6981988105027529, -0.6790800047277393, -0.6601384800071581, -0.6413737408469729, -0.6227849221813482, -0.6043708095572515, -0.58612985875281, -0.5680602147936716, -0.5501597303382303, -0.532425983408781, -0.5148562944513693, -0.4974477427124051, -0.4801971819249225, -0.46310125530177276, -0.4461564098370383, -0.42935890992051, -0.4127048502733062, -0.39619016821552855, -0.37981065527937735, -0.36356196818332004, -0.3474396391848254, -0.3314390858307866, -0.31555562012614397, -0.29978445714238433, -0.28412072308852715, -0.26855946286800264, -0.25309564714541155, -0.23772417894764453, -0.2224398998241565, -0.20723759559144073, -0.1921120016868744, -0.1770578081571641, -0.1620696643066311, -0.14714218303049426, -0.13226994485823584, -0.11744750173198458, -0.10266938054472192, -0.08793008646293607, -0.07322410605820187, -0.058545910271988244, -0.04388995723783976, -0.02925069498494871, -0.014622564046988798], \"yaxis\": \"y\"}],                        {\"legend\": {\"tracegroupgap\": 0}, \"template\": {\"data\": {\"bar\": [{\"error_x\": {\"color\": \"#2a3f5f\"}, \"error_y\": {\"color\": \"#2a3f5f\"}, \"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"bar\"}], \"barpolar\": [{\"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"barpolar\"}], \"carpet\": [{\"aaxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"baxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"type\": \"carpet\"}], \"choropleth\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"choropleth\"}], \"contour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"contour\"}], \"contourcarpet\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"contourcarpet\"}], \"heatmap\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmap\"}], \"heatmapgl\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmapgl\"}], \"histogram\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"histogram\"}], \"histogram2d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2d\"}], \"histogram2dcontour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2dcontour\"}], \"mesh3d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"mesh3d\"}], \"parcoords\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"parcoords\"}], \"pie\": [{\"automargin\": true, \"type\": \"pie\"}], \"scatter\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter\"}], \"scatter3d\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter3d\"}], \"scattercarpet\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattercarpet\"}], \"scattergeo\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergeo\"}], \"scattergl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergl\"}], \"scattermapbox\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattermapbox\"}], \"scatterpolar\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolar\"}], \"scatterpolargl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolargl\"}], \"scatterternary\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterternary\"}], \"surface\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"surface\"}], \"table\": [{\"cells\": {\"fill\": {\"color\": \"#EBF0F8\"}, \"line\": {\"color\": \"white\"}}, \"header\": {\"fill\": {\"color\": \"#C8D4E3\"}, \"line\": {\"color\": \"white\"}}, \"type\": \"table\"}]}, \"layout\": {\"annotationdefaults\": {\"arrowcolor\": \"#2a3f5f\", \"arrowhead\": 0, \"arrowwidth\": 1}, \"autotypenumbers\": \"strict\", \"coloraxis\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"colorscale\": {\"diverging\": [[0, \"#8e0152\"], [0.1, \"#c51b7d\"], [0.2, \"#de77ae\"], [0.3, \"#f1b6da\"], [0.4, \"#fde0ef\"], [0.5, \"#f7f7f7\"], [0.6, \"#e6f5d0\"], [0.7, \"#b8e186\"], [0.8, \"#7fbc41\"], [0.9, \"#4d9221\"], [1, \"#276419\"]], \"sequential\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"sequentialminus\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]]}, \"colorway\": [\"#636efa\", \"#EF553B\", \"#00cc96\", \"#ab63fa\", \"#FFA15A\", \"#19d3f3\", \"#FF6692\", \"#B6E880\", \"#FF97FF\", \"#FECB52\"], \"font\": {\"color\": \"#2a3f5f\"}, \"geo\": {\"bgcolor\": \"white\", \"lakecolor\": \"white\", \"landcolor\": \"#E5ECF6\", \"showlakes\": true, \"showland\": true, \"subunitcolor\": \"white\"}, \"hoverlabel\": {\"align\": \"left\"}, \"hovermode\": \"closest\", \"mapbox\": {\"style\": \"light\"}, \"paper_bgcolor\": \"white\", \"plot_bgcolor\": \"#E5ECF6\", \"polar\": {\"angularaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"radialaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"scene\": {\"xaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"yaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"zaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}}, \"shapedefaults\": {\"line\": {\"color\": \"#2a3f5f\"}}, \"ternary\": {\"aaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"baxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"caxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"title\": {\"x\": 0.05}, \"xaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}, \"yaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}}}, \"title\": {\"text\": \"velocidad del seguidor respecto al giro de leva\"}, \"xaxis\": {\"anchor\": \"y\", \"domain\": [0.0, 1.0], \"title\": {\"text\": \"theta[deg]\"}}, \"yaxis\": {\"anchor\": \"x\", \"domain\": [0.0, 1.0], \"title\": {\"text\": \"velocidad seguidor[m/s]\"}}},                        {\"responsive\": true}                    ).then(function(){\n",
       "                            \n",
       "var gd = document.getElementById('b30a78a9-52d1-4444-948a-64657b456176');\n",
       "var x = new MutationObserver(function (mutations, observer) {{\n",
       "        var display = window.getComputedStyle(gd).display;\n",
       "        if (!display || display === 'none') {{\n",
       "            console.log([gd, 'removed!']);\n",
       "            Plotly.purge(gd);\n",
       "            observer.disconnect();\n",
       "        }}\n",
       "}});\n",
       "\n",
       "// Listen for the removal of the full notebook cells\n",
       "var notebookContainer = gd.closest('#notebook-container');\n",
       "if (notebookContainer) {{\n",
       "    x.observe(notebookContainer, {childList: true});\n",
       "}}\n",
       "\n",
       "// Listen for the clearing of the current output cell\n",
       "var outputEl = gd.closest('.output');\n",
       "if (outputEl) {{\n",
       "    x.observe(outputEl, {childList: true});\n",
       "}}\n",
       "\n",
       "                        })                };                });            </script>        </div>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "#datos\n",
    "R = 16/1000 #[m]\n",
    "O=2000*((2*np.pi)/60) #[rad/s]\n",
    "#análisis\n",
    "th=np.arange(0,180,1) #creando lista numérica\n",
    "vth = np.array(np.deg2rad(th)) #transformado a una matriz\n",
    "vs=-(R/2)*np.sin(vth)*(1+((np.cos(vth))/np.sqrt(((np.cos(vth))**2)+3)))*O\n",
    "#plot\n",
    "fig=px.line(x=th,y=vs,labels={'x':'theta[deg]','y':'velocidad seguidor[m/s]'},title=\"velocidad del seguidor respecto al giro de leva\")\n",
    "fig.show()"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## coordendas normal tangencial\n",
    "![title](E-rectP_13-2.png)\n",
    "> El auto de carreras mostrado viaja a 90[km/h] cuando empieza la curva semicircular en A. El conductor incrementea su velocidad de manera uniforme hasta llegar a C a una velocidad de 144[km/h]. Cuál es la aceleración máxima del auto.\n",
    "Dado que la rapidez aumenta de manera uniforme, la aceleración tangencial es la que se mantiene constante.<br> Integrando $a_{t}ds=vdv$ se obtiene $$\\frac{v^2}{2}=a_{t}s+C$$<br>Evaluando para $$\\begin{vmatrix} \n",
    "   A: s=0, v=25[m/s]  \\\\\n",
    "   C:s=\\pi R, v=40[m/s]  \\\\\n",
    "      \\end{vmatrix} $$\n",
    "Luego, se tiene $$\\frac{v^2}{2}=1.55*s+312.5$$\n",
    "la aceleración normal, cambia respecto a la velocidad $$a_{n}=\\frac{v^2}{R}$$\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 40,
   "metadata": {},
   "outputs": [
    {
     "data": {
      "application/vnd.plotly.v1+json": {
       "config": {
        "plotlyServerURL": "https://plot.ly"
       },
       "data": [
        {
         "mode": "lines",
         "name": "a normal",
         "type": "scatter",
         "x": [
          0,
          1,
          2,
          3,
          4,
          5,
          6,
          7,
          8,
          9,
          10,
          11,
          12,
          13,
          14,
          15,
          16,
          17,
          18,
          19,
          20,
          21,
          22,
          23,
          24,
          25,
          26,
          27,
          28,
          29,
          30,
          31,
          32,
          33,
          34,
          35,
          36,
          37,
          38,
          39,
          40,
          41,
          42,
          43,
          44,
          45,
          46,
          47,
          48,
          49,
          50,
          51,
          52,
          53,
          54,
          55,
          56,
          57,
          58,
          59,
          60,
          61,
          62,
          63,
          64,
          65,
          66,
          67,
          68,
          69,
          70,
          71,
          72,
          73,
          74,
          75,
          76,
          77,
          78,
          79,
          80,
          81,
          82,
          83,
          84,
          85,
          86,
          87,
          88,
          89,
          90,
          91,
          92,
          93,
          94,
          95,
          96,
          97,
          98,
          99,
          100,
          101,
          102,
          103,
          104,
          105,
          106,
          107,
          108,
          109,
          110,
          111,
          112,
          113,
          114,
          115,
          116,
          117,
          118,
          119,
          120,
          121,
          122,
          123,
          124,
          125,
          126,
          127,
          128,
          129,
          130,
          131,
          132,
          133,
          134,
          135,
          136,
          137,
          138,
          139,
          140,
          141,
          142,
          143,
          144,
          145,
          146,
          147,
          148,
          149,
          150,
          151,
          152,
          153,
          154,
          155,
          156,
          157,
          158,
          159,
          160,
          161,
          162,
          163,
          164,
          165,
          166,
          167,
          168,
          169,
          170,
          171,
          172,
          173,
          174,
          175,
          176,
          177,
          178,
          179,
          180,
          181,
          182,
          183,
          184,
          185,
          186,
          187,
          188,
          189,
          190,
          191,
          192,
          193,
          194,
          195,
          196,
          197,
          198,
          199,
          200,
          201,
          202,
          203,
          204,
          205,
          206,
          207,
          208,
          209,
          210,
          211,
          212,
          213,
          214,
          215,
          216,
          217,
          218,
          219,
          220,
          221,
          222,
          223,
          224,
          225,
          226,
          227,
          228,
          229,
          230,
          231,
          232,
          233,
          234,
          235,
          236,
          237,
          238,
          239,
          240,
          241,
          242,
          243,
          244,
          245,
          246,
          247,
          248,
          249,
          250,
          251,
          252,
          253,
          254,
          255,
          256,
          257,
          258,
          259,
          260,
          261,
          262,
          263,
          264,
          265,
          266,
          267,
          268,
          269,
          270,
          271,
          272,
          273,
          274,
          275,
          276,
          277,
          278,
          279,
          280,
          281,
          282,
          283,
          284,
          285,
          286,
          287,
          288,
          289,
          290,
          291,
          292,
          293,
          294,
          295,
          296,
          297,
          298,
          299,
          300,
          301,
          302,
          303,
          304,
          305,
          306,
          307,
          308,
          309,
          310,
          311,
          312,
          313,
          314
         ],
         "y": [
          6.25,
          6.2810000000000015,
          6.312,
          6.343,
          6.374,
          6.405,
          6.436,
          6.467,
          6.497999999999999,
          6.529,
          6.56,
          6.591,
          6.622000000000001,
          6.652999999999999,
          6.684000000000001,
          6.715,
          6.746,
          6.777000000000002,
          6.808,
          6.8389999999999995,
          6.869999999999999,
          6.901,
          6.932,
          6.962999999999998,
          6.994000000000001,
          7.025,
          7.056000000000001,
          7.087000000000001,
          7.1179999999999986,
          7.149,
          7.18,
          7.211,
          7.242000000000002,
          7.272999999999999,
          7.303999999999999,
          7.335,
          7.3660000000000005,
          7.397,
          7.428,
          7.459,
          7.49,
          7.521,
          7.552,
          7.582999999999999,
          7.614,
          7.645000000000001,
          7.676,
          7.707000000000001,
          7.738,
          7.768999999999998,
          7.8,
          7.831,
          7.862,
          7.893000000000001,
          7.9239999999999995,
          7.955,
          7.985999999999999,
          8.017000000000001,
          8.048,
          8.079,
          8.11,
          8.141000000000002,
          8.172,
          8.203,
          8.234000000000002,
          8.264999999999999,
          8.296000000000001,
          8.327000000000002,
          8.358,
          8.389,
          8.42,
          8.451,
          8.482000000000001,
          8.513,
          8.544,
          8.575,
          8.606,
          8.637000000000002,
          8.668,
          8.699000000000002,
          8.73,
          8.761000000000001,
          8.792,
          8.823,
          8.854000000000001,
          8.884999999999998,
          8.916,
          8.947000000000001,
          8.978,
          9.009000000000002,
          9.04,
          9.071000000000002,
          9.102,
          9.133,
          9.164000000000001,
          9.195,
          9.226,
          9.257,
          9.288,
          9.319,
          9.350000000000001,
          9.381000000000002,
          9.412,
          9.443000000000001,
          9.474,
          9.505,
          9.536000000000001,
          9.567,
          9.597999999999999,
          9.629,
          9.660000000000002,
          9.691,
          9.722000000000001,
          9.753,
          9.783999999999999,
          9.815,
          9.846,
          9.877,
          9.907999999999998,
          9.939,
          9.97,
          10.001,
          10.032000000000002,
          10.062999999999999,
          10.094000000000001,
          10.125000000000002,
          10.156,
          10.187000000000001,
          10.218,
          10.248999999999999,
          10.280000000000003,
          10.311000000000002,
          10.342,
          10.372999999999998,
          10.404000000000002,
          10.435,
          10.466,
          10.497000000000003,
          10.528000000000002,
          10.559000000000001,
          10.59,
          10.620999999999999,
          10.652000000000001,
          10.683000000000002,
          10.714,
          10.745000000000003,
          10.775999999999996,
          10.807,
          10.838,
          10.869000000000003,
          10.9,
          10.931000000000001,
          10.962000000000003,
          10.992999999999997,
          11.024000000000001,
          11.055,
          11.086000000000002,
          11.116999999999997,
          11.148000000000001,
          11.179,
          11.21,
          11.240999999999996,
          11.272000000000002,
          11.302999999999999,
          11.334000000000001,
          11.365,
          11.395999999999999,
          11.427000000000003,
          11.458,
          11.489000000000003,
          11.519999999999998,
          11.550999999999997,
          11.582000000000003,
          11.613000000000001,
          11.644,
          11.675000000000002,
          11.705999999999996,
          11.736999999999998,
          11.768000000000004,
          11.799,
          11.83,
          11.861,
          11.892000000000003,
          11.923000000000002,
          11.953999999999999,
          11.984999999999998,
          12.015999999999996,
          12.047000000000002,
          12.078,
          12.109000000000002,
          12.14,
          12.171,
          12.202,
          12.233000000000004,
          12.264000000000003,
          12.295,
          12.325999999999999,
          12.357000000000003,
          12.388000000000002,
          12.419,
          12.450000000000003,
          12.481,
          12.512000000000002,
          12.543000000000005,
          12.574000000000002,
          12.605,
          12.636,
          12.667,
          12.698,
          12.729000000000001,
          12.759999999999998,
          12.790999999999997,
          12.822000000000001,
          12.853000000000003,
          12.884,
          12.914999999999997,
          12.946000000000002,
          12.976999999999999,
          13.008000000000003,
          13.038999999999998,
          13.07,
          13.100999999999997,
          13.132,
          13.163000000000004,
          13.193999999999999,
          13.224999999999998,
          13.255999999999997,
          13.287,
          13.318000000000005,
          13.349,
          13.380000000000003,
          13.410999999999996,
          13.441999999999998,
          13.473000000000003,
          13.503999999999998,
          13.535,
          13.566,
          13.596999999999998,
          13.628000000000004,
          13.659000000000002,
          13.69,
          13.720999999999998,
          13.752,
          13.783000000000005,
          13.814000000000004,
          13.844999999999997,
          13.876,
          13.907000000000004,
          13.938000000000002,
          13.969000000000001,
          14.000000000000002,
          14.030999999999997,
          14.061999999999998,
          14.093,
          14.124000000000002,
          14.155,
          14.186,
          14.216999999999999,
          14.248000000000005,
          14.279000000000003,
          14.310000000000002,
          14.341000000000001,
          14.372,
          14.402999999999999,
          14.434000000000001,
          14.465000000000002,
          14.495999999999997,
          14.527000000000001,
          14.558,
          14.588999999999999,
          14.62,
          14.650999999999996,
          14.682000000000002,
          14.713,
          14.743999999999998,
          14.774999999999999,
          14.806,
          14.837000000000003,
          14.868000000000002,
          14.899000000000001,
          14.929999999999998,
          14.960999999999999,
          14.991999999999997,
          15.023000000000001,
          15.053999999999998,
          15.085,
          15.115999999999996,
          15.146999999999998,
          15.178000000000003,
          15.208999999999998,
          15.240000000000002,
          15.270999999999997,
          15.302000000000003,
          15.333000000000002,
          15.364,
          15.395,
          15.425999999999998,
          15.457000000000003,
          15.488000000000005,
          15.519,
          15.549999999999997,
          15.580999999999996,
          15.611999999999998,
          15.643000000000004,
          15.674,
          15.704999999999998,
          15.735999999999997,
          15.767000000000001,
          15.798000000000004,
          15.829000000000002,
          15.86,
          15.890999999999998,
          15.921999999999999,
          15.953,
          15.984000000000002
         ]
        },
        {
         "mode": "lines",
         "name": "a total",
         "type": "scatter",
         "x": [
          0,
          1,
          2,
          3,
          4,
          5,
          6,
          7,
          8,
          9,
          10,
          11,
          12,
          13,
          14,
          15,
          16,
          17,
          18,
          19,
          20,
          21,
          22,
          23,
          24,
          25,
          26,
          27,
          28,
          29,
          30,
          31,
          32,
          33,
          34,
          35,
          36,
          37,
          38,
          39,
          40,
          41,
          42,
          43,
          44,
          45,
          46,
          47,
          48,
          49,
          50,
          51,
          52,
          53,
          54,
          55,
          56,
          57,
          58,
          59,
          60,
          61,
          62,
          63,
          64,
          65,
          66,
          67,
          68,
          69,
          70,
          71,
          72,
          73,
          74,
          75,
          76,
          77,
          78,
          79,
          80,
          81,
          82,
          83,
          84,
          85,
          86,
          87,
          88,
          89,
          90,
          91,
          92,
          93,
          94,
          95,
          96,
          97,
          98,
          99,
          100,
          101,
          102,
          103,
          104,
          105,
          106,
          107,
          108,
          109,
          110,
          111,
          112,
          113,
          114,
          115,
          116,
          117,
          118,
          119,
          120,
          121,
          122,
          123,
          124,
          125,
          126,
          127,
          128,
          129,
          130,
          131,
          132,
          133,
          134,
          135,
          136,
          137,
          138,
          139,
          140,
          141,
          142,
          143,
          144,
          145,
          146,
          147,
          148,
          149,
          150,
          151,
          152,
          153,
          154,
          155,
          156,
          157,
          158,
          159,
          160,
          161,
          162,
          163,
          164,
          165,
          166,
          167,
          168,
          169,
          170,
          171,
          172,
          173,
          174,
          175,
          176,
          177,
          178,
          179,
          180,
          181,
          182,
          183,
          184,
          185,
          186,
          187,
          188,
          189,
          190,
          191,
          192,
          193,
          194,
          195,
          196,
          197,
          198,
          199,
          200,
          201,
          202,
          203,
          204,
          205,
          206,
          207,
          208,
          209,
          210,
          211,
          212,
          213,
          214,
          215,
          216,
          217,
          218,
          219,
          220,
          221,
          222,
          223,
          224,
          225,
          226,
          227,
          228,
          229,
          230,
          231,
          232,
          233,
          234,
          235,
          236,
          237,
          238,
          239,
          240,
          241,
          242,
          243,
          244,
          245,
          246,
          247,
          248,
          249,
          250,
          251,
          252,
          253,
          254,
          255,
          256,
          257,
          258,
          259,
          260,
          261,
          262,
          263,
          264,
          265,
          266,
          267,
          268,
          269,
          270,
          271,
          272,
          273,
          274,
          275,
          276,
          277,
          278,
          279,
          280,
          281,
          282,
          283,
          284,
          285,
          286,
          287,
          288,
          289,
          290,
          291,
          292,
          293,
          294,
          295,
          296,
          297,
          298,
          299,
          300,
          301,
          302,
          303,
          304,
          305,
          306,
          307,
          308,
          309,
          310,
          311,
          312,
          313,
          314
         ],
         "y": [
          6.439332263519255,
          6.469425090377044,
          6.499526444288077,
          6.529636207324264,
          6.559754263690066,
          6.589880499675241,
          6.620014803608826,
          6.6501570658143105,
          6.680307178565967,
          6.71046503604631,
          6.7406305343046355,
          6.77080357121664,
          6.800984046445045,
          6.831171861401233,
          6.861366919207865,
          6.891569124662395,
          6.921778384201564,
          6.951994605866724,
          6.982217699270054,
          7.012447575561617,
          7.042684147397212,
          7.072927328907035,
          7.103177035665098,
          7.133433184659402,
          7.163695694262844,
          7.193964484204798,
          7.22423947554343,
          7.2545205906386405,
          7.284807753125678,
          7.315100887889381,
          7.345399921039017,
          7.37570477988375,
          7.406015392908661,
          7.436331689751338,
          7.466653601179044,
          7.496981059066377,
          7.527313996373475,
          7.557652347124734,
          7.587996046388006,
          7.618345030254274,
          7.648699235817814,
          7.679058601156785,
          7.709423065314291,
          7.73979256827985,
          7.770167050971298,
          7.8005464552170976,
          7.830930723739038,
          7.861319800135345,
          7.89171362886414,
          7.92211215522729,
          7.9525153253546135,
          7.982923086188418,
          8.0133353854684,
          8.043752171716879,
          8.074173394224328,
          8.104599003035252,
          8.135028948934355,
          8.165463183433014,
          8.19590165875604,
          8.226344327828736,
          8.256791144264216,
          8.287242062351023,
          8.317697037040963,
          8.348156023937262,
          8.378618979282924,
          8.409085859949343,
          8.439556623425192,
          8.470031227805482,
          8.50050963178091,
          8.530991794627397,
          8.561477676195857,
          8.591967236902153,
          8.6224604377173,
          8.652957240157841,
          8.68345760627643,
          8.713961498652607,
          8.74446888038376,
          8.774979715076272,
          8.80549396683684,
          8.836011600264003,
          8.866532580439774,
          8.897056872921517,
          8.927584443733926,
          8.958115259361202,
          8.98864928673936,
          9.01918649324871,
          9.04972684670648,
          9.080270315359561,
          9.110816867877435,
          9.14136647334522,
          9.171919101256835,
          9.202474721508342,
          9.233033304391359,
          9.26359482058666,
          9.294159241157859,
          9.324726537545217,
          9.355296681559597,
          9.3858696453765,
          9.41644540153024,
          9.44702392290821,
          9.477605182745272,
          9.508189154618247,
          9.538775812440505,
          9.56936513045667,
          9.599957083237404,
          9.630551645674302,
          9.661148792974883,
          9.69174850065766,
          9.722350744547327,
          9.75295550077001,
          9.783562745748608,
          9.81417245619823,
          9.844784609121726,
          9.87539918180526,
          9.906016151814006,
          9.9366354969879,
          9.967257195437469,
          9.99788122553974,
          10.028507565934223,
          10.059136195518978,
          10.089767093446707,
          10.12040023912098,
          10.151035612192484,
          10.181673192555337,
          10.21231296034351,
          10.242954895927252,
          10.273598979909622,
          10.304245193123077,
          10.33489351662609,
          10.365543931699868,
          10.396196419845099,
          10.426850962778744,
          10.45750754243094,
          10.488166140941892,
          10.518826740658866,
          10.549489324133184,
          10.580153874117332,
          10.610820373562078,
          10.641488805613623,
          10.672159153610858,
          10.702831401082612,
          10.733505531744974,
          10.764181529498655,
          10.794859378426382,
          10.82553906279036,
          10.856220567029764,
          10.886903875758247,
          10.91758897376156,
          10.948275845995113,
          10.978964477581666,
          11.009654853808996,
          11.040346960127659,
          11.071040782148717,
          11.10173630564156,
          11.132433516531774,
          11.163132400898952,
          11.193832944974659,
          11.22453513514034,
          11.255238957925329,
          11.285944400004814,
          11.316651448197918,
          11.347360089465738,
          11.378070310909493,
          11.408782099768581,
          11.439495443418824,
          11.4702103293706,
          11.500926745267096,
          11.531644678882543,
          11.562364118120481,
          11.593085051012093,
          11.62380746571449,
          11.654531350509119,
          11.6852566938001,
          11.715983484112636,
          11.746711710091468,
          11.777441360499319,
          11.808172424215353,
          11.838904890233723,
          11.86963874766204,
          11.900373985719945,
          11.931110593737701,
          11.961848561154753,
          11.99258787751835,
          12.023328532482179,
          12.054070515805023,
          12.08481381734944,
          12.115558427080442,
          12.146304335064228,
          12.177051531466883,
          12.207800006553189,
          12.238549750685333,
          12.269300754321739,
          12.30005300801586,
          12.330806502415003,
          12.361561228259157,
          12.392317176379889,
          12.423074337699182,
          12.453832703228356,
          12.484592264066938,
          12.515353011401636,
          12.546114936505248,
          12.576878030735609,
          12.607642285534597,
          12.638407692427085,
          12.669174243019947,
          12.699941929001094,
          12.730710742138475,
          12.761480674279142,
          12.792251717348279,
          12.823023863348304,
          12.853797104357916,
          12.884571432531231,
          12.915346840096863,
          12.946123319357039,
          12.976900862686746,
          13.00767946253289,
          13.038459111413436,
          13.069239801916558,
          13.100021526699873,
          13.130804278489569,
          13.161588050079672,
          13.192372834331206,
          13.223158624171457,
          13.253945412593191,
          13.284733192653889,
          13.31552195747504,
          13.346311700241378,
          13.37710241420017,
          13.407894092660493,
          13.438686728992533,
          13.469480316626921,
          13.500274849053996,
          13.531070319823186,
          13.561866722542295,
          13.592664050876852,
          13.623462298549514,
          13.654261459339352,
          13.68506152708127,
          13.715862495665379,
          13.746664359036343,
          13.777467111192827,
          13.808270746186865,
          13.839075258123284,
          13.869880641159106,
          13.900686889502984,
          13.931493997414632,
          13.962301959204291,
          13.993110769232127,
          14.023920421907707,
          14.054730911689488,
          14.08554223308425,
          14.116354380646582,
          14.147167348978378,
          14.177981132728313,
          14.208795726591331,
          14.239611125308162,
          14.270427323664839,
          14.301244316492182,
          14.33206209866536,
          14.362880665103367,
          14.393700010768603,
          14.424520130666393,
          14.455341019844534,
          14.486162673392839,
          14.516985086442709,
          14.547808254166675,
          14.57863217177798,
          14.60945683453016,
          14.640282237716594,
          14.671108376670114,
          14.701935246762584,
          14.732762843404489,
          14.763591162044554,
          14.794420198169307,
          14.825249947302742,
          14.85608040500589,
          14.886911566876455,
          14.917743428548437,
          14.948575985691749,
          14.979409234011868,
          15.010243169249456,
          15.041077787180011,
          15.071913083613504,
          15.102749054394039,
          15.133585695399486,
          15.164423002541179,
          15.19526097176353,
          15.22609959904374,
          15.256938880391441,
          15.28777881184837,
          15.318619389488077,
          15.34946060941556,
          15.380302467767013,
          15.411144960709443,
          15.441988084440423,
          15.472831835187765,
          15.50367620920922,
          15.53452120279219,
          15.56536681225342,
          15.596213033938719,
          15.627059864222698,
          15.657907299508446,
          15.68875533622728,
          15.719603970838454,
          15.750453199828886,
          15.781303019712915,
          15.812153427032003,
          15.843004418354495,
          15.873855990275334,
          15.904708139415828,
          15.935560862423387,
          15.966414155971275,
          15.99726801675836,
          16.02812244150886,
          16.05897742697212
         ]
        }
       ],
       "layout": {
        "autosize": true,
        "shapes": [
         {
          "type": "line",
          "x0": 0,
          "x1": 1,
          "xref": "x domain",
          "y0": 1.55,
          "y1": 1.55,
          "yref": "y"
         },
         {
          "type": "line",
          "x0": 0,
          "x1": 1,
          "xref": "x domain",
          "y0": 0,
          "y1": 0,
          "yref": "y"
         }
        ],
        "template": {
         "data": {
          "bar": [
           {
            "error_x": {
             "color": "#2a3f5f"
            },
            "error_y": {
             "color": "#2a3f5f"
            },
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "bar"
           }
          ],
          "barpolar": [
           {
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "barpolar"
           }
          ],
          "carpet": [
           {
            "aaxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "baxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "type": "carpet"
           }
          ],
          "choropleth": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "choropleth"
           }
          ],
          "contour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "contour"
           }
          ],
          "contourcarpet": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "contourcarpet"
           }
          ],
          "heatmap": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmap"
           }
          ],
          "heatmapgl": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmapgl"
           }
          ],
          "histogram": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "histogram"
           }
          ],
          "histogram2d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2d"
           }
          ],
          "histogram2dcontour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2dcontour"
           }
          ],
          "mesh3d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "mesh3d"
           }
          ],
          "parcoords": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "parcoords"
           }
          ],
          "pie": [
           {
            "automargin": true,
            "type": "pie"
           }
          ],
          "scatter": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter"
           }
          ],
          "scatter3d": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter3d"
           }
          ],
          "scattercarpet": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattercarpet"
           }
          ],
          "scattergeo": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergeo"
           }
          ],
          "scattergl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergl"
           }
          ],
          "scattermapbox": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattermapbox"
           }
          ],
          "scatterpolar": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolar"
           }
          ],
          "scatterpolargl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolargl"
           }
          ],
          "scatterternary": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterternary"
           }
          ],
          "surface": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "surface"
           }
          ],
          "table": [
           {
            "cells": {
             "fill": {
              "color": "#EBF0F8"
             },
             "line": {
              "color": "white"
             }
            },
            "header": {
             "fill": {
              "color": "#C8D4E3"
             },
             "line": {
              "color": "white"
             }
            },
            "type": "table"
           }
          ]
         },
         "layout": {
          "annotationdefaults": {
           "arrowcolor": "#2a3f5f",
           "arrowhead": 0,
           "arrowwidth": 1
          },
          "autotypenumbers": "strict",
          "coloraxis": {
           "colorbar": {
            "outlinewidth": 0,
            "ticks": ""
           }
          },
          "colorscale": {
           "diverging": [
            [
             0,
             "#8e0152"
            ],
            [
             0.1,
             "#c51b7d"
            ],
            [
             0.2,
             "#de77ae"
            ],
            [
             0.3,
             "#f1b6da"
            ],
            [
             0.4,
             "#fde0ef"
            ],
            [
             0.5,
             "#f7f7f7"
            ],
            [
             0.6,
             "#e6f5d0"
            ],
            [
             0.7,
             "#b8e186"
            ],
            [
             0.8,
             "#7fbc41"
            ],
            [
             0.9,
             "#4d9221"
            ],
            [
             1,
             "#276419"
            ]
           ],
           "sequential": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ],
           "sequentialminus": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ]
          },
          "colorway": [
           "#636efa",
           "#EF553B",
           "#00cc96",
           "#ab63fa",
           "#FFA15A",
           "#19d3f3",
           "#FF6692",
           "#B6E880",
           "#FF97FF",
           "#FECB52"
          ],
          "font": {
           "color": "#2a3f5f"
          },
          "geo": {
           "bgcolor": "white",
           "lakecolor": "white",
           "landcolor": "#E5ECF6",
           "showlakes": true,
           "showland": true,
           "subunitcolor": "white"
          },
          "hoverlabel": {
           "align": "left"
          },
          "hovermode": "closest",
          "mapbox": {
           "style": "light"
          },
          "paper_bgcolor": "white",
          "plot_bgcolor": "#E5ECF6",
          "polar": {
           "angularaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "radialaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "scene": {
           "xaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "yaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "zaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           }
          },
          "shapedefaults": {
           "line": {
            "color": "#2a3f5f"
           }
          },
          "ternary": {
           "aaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "baxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "caxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "title": {
           "x": 0.05
          },
          "xaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          },
          "yaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          }
         }
        },
        "title": {
         "text": "aceleración con respecto a la distancia"
        },
        "xaxis": {
         "autorange": true,
         "range": [
          0,
          314
         ],
         "title": {
          "text": "s[m]"
         },
         "type": "linear"
        },
        "yaxis": {
         "autorange": true,
         "range": [
          -0.06285314061437229,
          16.907494825266145
         ],
         "title": {
          "text": "[m/s^2]"
         },
         "type": "linear"
        }
       }
      },
      "image/png": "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",
      "text/html": [
       "<div>                            <div id=\"aaa6a693-3145-4016-8b8b-5408cf4b0515\" class=\"plotly-graph-div\" style=\"height:525px; width:100%;\"></div>            <script type=\"text/javascript\">                require([\"plotly\"], function(Plotly) {                    window.PLOTLYENV=window.PLOTLYENV || {};                                    if (document.getElementById(\"aaa6a693-3145-4016-8b8b-5408cf4b0515\")) {                    Plotly.newPlot(                        \"aaa6a693-3145-4016-8b8b-5408cf4b0515\",                        [{\"mode\": \"lines\", \"name\": \"a normal\", \"type\": \"scatter\", \"x\": [0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0, 17.0, 18.0, 19.0, 20.0, 21.0, 22.0, 23.0, 24.0, 25.0, 26.0, 27.0, 28.0, 29.0, 30.0, 31.0, 32.0, 33.0, 34.0, 35.0, 36.0, 37.0, 38.0, 39.0, 40.0, 41.0, 42.0, 43.0, 44.0, 45.0, 46.0, 47.0, 48.0, 49.0, 50.0, 51.0, 52.0, 53.0, 54.0, 55.0, 56.0, 57.0, 58.0, 59.0, 60.0, 61.0, 62.0, 63.0, 64.0, 65.0, 66.0, 67.0, 68.0, 69.0, 70.0, 71.0, 72.0, 73.0, 74.0, 75.0, 76.0, 77.0, 78.0, 79.0, 80.0, 81.0, 82.0, 83.0, 84.0, 85.0, 86.0, 87.0, 88.0, 89.0, 90.0, 91.0, 92.0, 93.0, 94.0, 95.0, 96.0, 97.0, 98.0, 99.0, 100.0, 101.0, 102.0, 103.0, 104.0, 105.0, 106.0, 107.0, 108.0, 109.0, 110.0, 111.0, 112.0, 113.0, 114.0, 115.0, 116.0, 117.0, 118.0, 119.0, 120.0, 121.0, 122.0, 123.0, 124.0, 125.0, 126.0, 127.0, 128.0, 129.0, 130.0, 131.0, 132.0, 133.0, 134.0, 135.0, 136.0, 137.0, 138.0, 139.0, 140.0, 141.0, 142.0, 143.0, 144.0, 145.0, 146.0, 147.0, 148.0, 149.0, 150.0, 151.0, 152.0, 153.0, 154.0, 155.0, 156.0, 157.0, 158.0, 159.0, 160.0, 161.0, 162.0, 163.0, 164.0, 165.0, 166.0, 167.0, 168.0, 169.0, 170.0, 171.0, 172.0, 173.0, 174.0, 175.0, 176.0, 177.0, 178.0, 179.0, 180.0, 181.0, 182.0, 183.0, 184.0, 185.0, 186.0, 187.0, 188.0, 189.0, 190.0, 191.0, 192.0, 193.0, 194.0, 195.0, 196.0, 197.0, 198.0, 199.0, 200.0, 201.0, 202.0, 203.0, 204.0, 205.0, 206.0, 207.0, 208.0, 209.0, 210.0, 211.0, 212.0, 213.0, 214.0, 215.0, 216.0, 217.0, 218.0, 219.0, 220.0, 221.0, 222.0, 223.0, 224.0, 225.0, 226.0, 227.0, 228.0, 229.0, 230.0, 231.0, 232.0, 233.0, 234.0, 235.0, 236.0, 237.0, 238.0, 239.0, 240.0, 241.0, 242.0, 243.0, 244.0, 245.0, 246.0, 247.0, 248.0, 249.0, 250.0, 251.0, 252.0, 253.0, 254.0, 255.0, 256.0, 257.0, 258.0, 259.0, 260.0, 261.0, 262.0, 263.0, 264.0, 265.0, 266.0, 267.0, 268.0, 269.0, 270.0, 271.0, 272.0, 273.0, 274.0, 275.0, 276.0, 277.0, 278.0, 279.0, 280.0, 281.0, 282.0, 283.0, 284.0, 285.0, 286.0, 287.0, 288.0, 289.0, 290.0, 291.0, 292.0, 293.0, 294.0, 295.0, 296.0, 297.0, 298.0, 299.0, 300.0, 301.0, 302.0, 303.0, 304.0, 305.0, 306.0, 307.0, 308.0, 309.0, 310.0, 311.0, 312.0, 313.0, 314.0], \"y\": [6.25, 6.2810000000000015, 6.312, 6.343, 6.374, 6.405, 6.436, 6.467, 6.497999999999999, 6.529, 6.56, 6.591, 6.622000000000001, 6.652999999999999, 6.684000000000001, 6.715, 6.746, 6.777000000000002, 6.808, 6.8389999999999995, 6.869999999999999, 6.901, 6.932, 6.962999999999998, 6.994000000000001, 7.025, 7.056000000000001, 7.087000000000001, 7.1179999999999986, 7.149, 7.18, 7.211, 7.242000000000002, 7.272999999999999, 7.303999999999999, 7.335, 7.3660000000000005, 7.397, 7.428, 7.459, 7.49, 7.521, 7.552, 7.582999999999999, 7.614, 7.645000000000001, 7.676, 7.707000000000001, 7.738, 7.768999999999998, 7.8, 7.831, 7.862, 7.893000000000001, 7.9239999999999995, 7.955, 7.985999999999999, 8.017000000000001, 8.048, 8.079, 8.11, 8.141000000000002, 8.172, 8.203, 8.234000000000002, 8.264999999999999, 8.296000000000001, 8.327000000000002, 8.358, 8.389, 8.42, 8.451, 8.482000000000001, 8.513, 8.544, 8.575, 8.606, 8.637000000000002, 8.668, 8.699000000000002, 8.73, 8.761000000000001, 8.792, 8.823, 8.854000000000001, 8.884999999999998, 8.916, 8.947000000000001, 8.978, 9.009000000000002, 9.04, 9.071000000000002, 9.102, 9.133, 9.164000000000001, 9.195, 9.226, 9.257, 9.288, 9.319, 9.350000000000001, 9.381000000000002, 9.412, 9.443000000000001, 9.474, 9.505, 9.536000000000001, 9.567, 9.597999999999999, 9.629, 9.660000000000002, 9.691, 9.722000000000001, 9.753, 9.783999999999999, 9.815, 9.846, 9.877, 9.907999999999998, 9.939, 9.97, 10.001, 10.032000000000002, 10.062999999999999, 10.094000000000001, 10.125000000000002, 10.156, 10.187000000000001, 10.218, 10.248999999999999, 10.280000000000003, 10.311000000000002, 10.342, 10.372999999999998, 10.404000000000002, 10.435, 10.466, 10.497000000000003, 10.528000000000002, 10.559000000000001, 10.59, 10.620999999999999, 10.652000000000001, 10.683000000000002, 10.714, 10.745000000000003, 10.775999999999996, 10.807, 10.838, 10.869000000000003, 10.9, 10.931000000000001, 10.962000000000003, 10.992999999999997, 11.024000000000001, 11.055, 11.086000000000002, 11.116999999999997, 11.148000000000001, 11.179, 11.21, 11.240999999999996, 11.272000000000002, 11.302999999999999, 11.334000000000001, 11.365, 11.395999999999999, 11.427000000000003, 11.458, 11.489000000000003, 11.519999999999998, 11.550999999999997, 11.582000000000003, 11.613000000000001, 11.644, 11.675000000000002, 11.705999999999996, 11.736999999999998, 11.768000000000004, 11.799, 11.83, 11.861, 11.892000000000003, 11.923000000000002, 11.953999999999999, 11.984999999999998, 12.015999999999996, 12.047000000000002, 12.078, 12.109000000000002, 12.14, 12.171, 12.202, 12.233000000000004, 12.264000000000003, 12.295, 12.325999999999999, 12.357000000000003, 12.388000000000002, 12.419, 12.450000000000003, 12.481, 12.512000000000002, 12.543000000000005, 12.574000000000002, 12.605, 12.636, 12.667, 12.698, 12.729000000000001, 12.759999999999998, 12.790999999999997, 12.822000000000001, 12.853000000000003, 12.884, 12.914999999999997, 12.946000000000002, 12.976999999999999, 13.008000000000003, 13.038999999999998, 13.07, 13.100999999999997, 13.132, 13.163000000000004, 13.193999999999999, 13.224999999999998, 13.255999999999997, 13.287, 13.318000000000005, 13.349, 13.380000000000003, 13.410999999999996, 13.441999999999998, 13.473000000000003, 13.503999999999998, 13.535, 13.566, 13.596999999999998, 13.628000000000004, 13.659000000000002, 13.69, 13.720999999999998, 13.752, 13.783000000000005, 13.814000000000004, 13.844999999999997, 13.876, 13.907000000000004, 13.938000000000002, 13.969000000000001, 14.000000000000002, 14.030999999999997, 14.061999999999998, 14.093, 14.124000000000002, 14.155, 14.186, 14.216999999999999, 14.248000000000005, 14.279000000000003, 14.310000000000002, 14.341000000000001, 14.372, 14.402999999999999, 14.434000000000001, 14.465000000000002, 14.495999999999997, 14.527000000000001, 14.558, 14.588999999999999, 14.62, 14.650999999999996, 14.682000000000002, 14.713, 14.743999999999998, 14.774999999999999, 14.806, 14.837000000000003, 14.868000000000002, 14.899000000000001, 14.929999999999998, 14.960999999999999, 14.991999999999997, 15.023000000000001, 15.053999999999998, 15.085, 15.115999999999996, 15.146999999999998, 15.178000000000003, 15.208999999999998, 15.240000000000002, 15.270999999999997, 15.302000000000003, 15.333000000000002, 15.364, 15.395, 15.425999999999998, 15.457000000000003, 15.488000000000005, 15.519, 15.549999999999997, 15.580999999999996, 15.611999999999998, 15.643000000000004, 15.674, 15.704999999999998, 15.735999999999997, 15.767000000000001, 15.798000000000004, 15.829000000000002, 15.86, 15.890999999999998, 15.921999999999999, 15.953, 15.984000000000002]}, {\"mode\": \"lines\", \"name\": \"a total\", \"type\": \"scatter\", \"x\": [0.0, 1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0, 11.0, 12.0, 13.0, 14.0, 15.0, 16.0, 17.0, 18.0, 19.0, 20.0, 21.0, 22.0, 23.0, 24.0, 25.0, 26.0, 27.0, 28.0, 29.0, 30.0, 31.0, 32.0, 33.0, 34.0, 35.0, 36.0, 37.0, 38.0, 39.0, 40.0, 41.0, 42.0, 43.0, 44.0, 45.0, 46.0, 47.0, 48.0, 49.0, 50.0, 51.0, 52.0, 53.0, 54.0, 55.0, 56.0, 57.0, 58.0, 59.0, 60.0, 61.0, 62.0, 63.0, 64.0, 65.0, 66.0, 67.0, 68.0, 69.0, 70.0, 71.0, 72.0, 73.0, 74.0, 75.0, 76.0, 77.0, 78.0, 79.0, 80.0, 81.0, 82.0, 83.0, 84.0, 85.0, 86.0, 87.0, 88.0, 89.0, 90.0, 91.0, 92.0, 93.0, 94.0, 95.0, 96.0, 97.0, 98.0, 99.0, 100.0, 101.0, 102.0, 103.0, 104.0, 105.0, 106.0, 107.0, 108.0, 109.0, 110.0, 111.0, 112.0, 113.0, 114.0, 115.0, 116.0, 117.0, 118.0, 119.0, 120.0, 121.0, 122.0, 123.0, 124.0, 125.0, 126.0, 127.0, 128.0, 129.0, 130.0, 131.0, 132.0, 133.0, 134.0, 135.0, 136.0, 137.0, 138.0, 139.0, 140.0, 141.0, 142.0, 143.0, 144.0, 145.0, 146.0, 147.0, 148.0, 149.0, 150.0, 151.0, 152.0, 153.0, 154.0, 155.0, 156.0, 157.0, 158.0, 159.0, 160.0, 161.0, 162.0, 163.0, 164.0, 165.0, 166.0, 167.0, 168.0, 169.0, 170.0, 171.0, 172.0, 173.0, 174.0, 175.0, 176.0, 177.0, 178.0, 179.0, 180.0, 181.0, 182.0, 183.0, 184.0, 185.0, 186.0, 187.0, 188.0, 189.0, 190.0, 191.0, 192.0, 193.0, 194.0, 195.0, 196.0, 197.0, 198.0, 199.0, 200.0, 201.0, 202.0, 203.0, 204.0, 205.0, 206.0, 207.0, 208.0, 209.0, 210.0, 211.0, 212.0, 213.0, 214.0, 215.0, 216.0, 217.0, 218.0, 219.0, 220.0, 221.0, 222.0, 223.0, 224.0, 225.0, 226.0, 227.0, 228.0, 229.0, 230.0, 231.0, 232.0, 233.0, 234.0, 235.0, 236.0, 237.0, 238.0, 239.0, 240.0, 241.0, 242.0, 243.0, 244.0, 245.0, 246.0, 247.0, 248.0, 249.0, 250.0, 251.0, 252.0, 253.0, 254.0, 255.0, 256.0, 257.0, 258.0, 259.0, 260.0, 261.0, 262.0, 263.0, 264.0, 265.0, 266.0, 267.0, 268.0, 269.0, 270.0, 271.0, 272.0, 273.0, 274.0, 275.0, 276.0, 277.0, 278.0, 279.0, 280.0, 281.0, 282.0, 283.0, 284.0, 285.0, 286.0, 287.0, 288.0, 289.0, 290.0, 291.0, 292.0, 293.0, 294.0, 295.0, 296.0, 297.0, 298.0, 299.0, 300.0, 301.0, 302.0, 303.0, 304.0, 305.0, 306.0, 307.0, 308.0, 309.0, 310.0, 311.0, 312.0, 313.0, 314.0], \"y\": [6.439332263519255, 6.469425090377044, 6.499526444288077, 6.529636207324264, 6.559754263690066, 6.589880499675241, 6.620014803608826, 6.6501570658143105, 6.680307178565967, 6.71046503604631, 6.7406305343046355, 6.77080357121664, 6.800984046445045, 6.831171861401233, 6.861366919207865, 6.891569124662395, 6.921778384201564, 6.951994605866724, 6.982217699270054, 7.012447575561617, 7.042684147397212, 7.072927328907035, 7.103177035665098, 7.133433184659402, 7.163695694262844, 7.193964484204798, 7.22423947554343, 7.2545205906386405, 7.284807753125678, 7.315100887889381, 7.345399921039017, 7.37570477988375, 7.406015392908661, 7.436331689751338, 7.466653601179044, 7.496981059066377, 7.527313996373475, 7.557652347124734, 7.587996046388006, 7.618345030254274, 7.648699235817814, 7.679058601156785, 7.709423065314291, 7.73979256827985, 7.770167050971298, 7.8005464552170976, 7.830930723739038, 7.861319800135345, 7.89171362886414, 7.92211215522729, 7.9525153253546135, 7.982923086188418, 8.0133353854684, 8.043752171716879, 8.074173394224328, 8.104599003035252, 8.135028948934355, 8.165463183433014, 8.19590165875604, 8.226344327828736, 8.256791144264216, 8.287242062351023, 8.317697037040963, 8.348156023937262, 8.378618979282924, 8.409085859949343, 8.439556623425192, 8.470031227805482, 8.50050963178091, 8.530991794627397, 8.561477676195857, 8.591967236902153, 8.6224604377173, 8.652957240157841, 8.68345760627643, 8.713961498652607, 8.74446888038376, 8.774979715076272, 8.80549396683684, 8.836011600264003, 8.866532580439774, 8.897056872921517, 8.927584443733926, 8.958115259361202, 8.98864928673936, 9.01918649324871, 9.04972684670648, 9.080270315359561, 9.110816867877435, 9.14136647334522, 9.171919101256835, 9.202474721508342, 9.233033304391359, 9.26359482058666, 9.294159241157859, 9.324726537545217, 9.355296681559597, 9.3858696453765, 9.41644540153024, 9.44702392290821, 9.477605182745272, 9.508189154618247, 9.538775812440505, 9.56936513045667, 9.599957083237404, 9.630551645674302, 9.661148792974883, 9.69174850065766, 9.722350744547327, 9.75295550077001, 9.783562745748608, 9.81417245619823, 9.844784609121726, 9.87539918180526, 9.906016151814006, 9.9366354969879, 9.967257195437469, 9.99788122553974, 10.028507565934223, 10.059136195518978, 10.089767093446707, 10.12040023912098, 10.151035612192484, 10.181673192555337, 10.21231296034351, 10.242954895927252, 10.273598979909622, 10.304245193123077, 10.33489351662609, 10.365543931699868, 10.396196419845099, 10.426850962778744, 10.45750754243094, 10.488166140941892, 10.518826740658866, 10.549489324133184, 10.580153874117332, 10.610820373562078, 10.641488805613623, 10.672159153610858, 10.702831401082612, 10.733505531744974, 10.764181529498655, 10.794859378426382, 10.82553906279036, 10.856220567029764, 10.886903875758247, 10.91758897376156, 10.948275845995113, 10.978964477581666, 11.009654853808996, 11.040346960127659, 11.071040782148717, 11.10173630564156, 11.132433516531774, 11.163132400898952, 11.193832944974659, 11.22453513514034, 11.255238957925329, 11.285944400004814, 11.316651448197918, 11.347360089465738, 11.378070310909493, 11.408782099768581, 11.439495443418824, 11.4702103293706, 11.500926745267096, 11.531644678882543, 11.562364118120481, 11.593085051012093, 11.62380746571449, 11.654531350509119, 11.6852566938001, 11.715983484112636, 11.746711710091468, 11.777441360499319, 11.808172424215353, 11.838904890233723, 11.86963874766204, 11.900373985719945, 11.931110593737701, 11.961848561154753, 11.99258787751835, 12.023328532482179, 12.054070515805023, 12.08481381734944, 12.115558427080442, 12.146304335064228, 12.177051531466883, 12.207800006553189, 12.238549750685333, 12.269300754321739, 12.30005300801586, 12.330806502415003, 12.361561228259157, 12.392317176379889, 12.423074337699182, 12.453832703228356, 12.484592264066938, 12.515353011401636, 12.546114936505248, 12.576878030735609, 12.607642285534597, 12.638407692427085, 12.669174243019947, 12.699941929001094, 12.730710742138475, 12.761480674279142, 12.792251717348279, 12.823023863348304, 12.853797104357916, 12.884571432531231, 12.915346840096863, 12.946123319357039, 12.976900862686746, 13.00767946253289, 13.038459111413436, 13.069239801916558, 13.100021526699873, 13.130804278489569, 13.161588050079672, 13.192372834331206, 13.223158624171457, 13.253945412593191, 13.284733192653889, 13.31552195747504, 13.346311700241378, 13.37710241420017, 13.407894092660493, 13.438686728992533, 13.469480316626921, 13.500274849053996, 13.531070319823186, 13.561866722542295, 13.592664050876852, 13.623462298549514, 13.654261459339352, 13.68506152708127, 13.715862495665379, 13.746664359036343, 13.777467111192827, 13.808270746186865, 13.839075258123284, 13.869880641159106, 13.900686889502984, 13.931493997414632, 13.962301959204291, 13.993110769232127, 14.023920421907707, 14.054730911689488, 14.08554223308425, 14.116354380646582, 14.147167348978378, 14.177981132728313, 14.208795726591331, 14.239611125308162, 14.270427323664839, 14.301244316492182, 14.33206209866536, 14.362880665103367, 14.393700010768603, 14.424520130666393, 14.455341019844534, 14.486162673392839, 14.516985086442709, 14.547808254166675, 14.57863217177798, 14.60945683453016, 14.640282237716594, 14.671108376670114, 14.701935246762584, 14.732762843404489, 14.763591162044554, 14.794420198169307, 14.825249947302742, 14.85608040500589, 14.886911566876455, 14.917743428548437, 14.948575985691749, 14.979409234011868, 15.010243169249456, 15.041077787180011, 15.071913083613504, 15.102749054394039, 15.133585695399486, 15.164423002541179, 15.19526097176353, 15.22609959904374, 15.256938880391441, 15.28777881184837, 15.318619389488077, 15.34946060941556, 15.380302467767013, 15.411144960709443, 15.441988084440423, 15.472831835187765, 15.50367620920922, 15.53452120279219, 15.56536681225342, 15.596213033938719, 15.627059864222698, 15.657907299508446, 15.68875533622728, 15.719603970838454, 15.750453199828886, 15.781303019712915, 15.812153427032003, 15.843004418354495, 15.873855990275334, 15.904708139415828, 15.935560862423387, 15.966414155971275, 15.99726801675836, 16.02812244150886, 16.05897742697212]}],                        {\"shapes\": [{\"type\": \"line\", \"x0\": 0, \"x1\": 1, \"xref\": \"x domain\", \"y0\": 1.55, \"y1\": 1.55, \"yref\": \"y\"}, {\"type\": \"line\", \"x0\": 0, \"x1\": 1, \"xref\": \"x domain\", \"y0\": 0, \"y1\": 0, \"yref\": \"y\"}], \"template\": {\"data\": {\"bar\": [{\"error_x\": {\"color\": \"#2a3f5f\"}, \"error_y\": {\"color\": \"#2a3f5f\"}, \"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"bar\"}], \"barpolar\": [{\"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"barpolar\"}], \"carpet\": [{\"aaxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"baxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"type\": \"carpet\"}], \"choropleth\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"choropleth\"}], \"contour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"contour\"}], \"contourcarpet\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"contourcarpet\"}], \"heatmap\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmap\"}], \"heatmapgl\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmapgl\"}], \"histogram\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"histogram\"}], \"histogram2d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2d\"}], \"histogram2dcontour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2dcontour\"}], \"mesh3d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"mesh3d\"}], \"parcoords\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"parcoords\"}], \"pie\": [{\"automargin\": true, \"type\": \"pie\"}], \"scatter\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter\"}], \"scatter3d\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter3d\"}], \"scattercarpet\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattercarpet\"}], \"scattergeo\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergeo\"}], \"scattergl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergl\"}], \"scattermapbox\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattermapbox\"}], \"scatterpolar\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolar\"}], \"scatterpolargl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolargl\"}], \"scatterternary\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterternary\"}], \"surface\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"surface\"}], \"table\": [{\"cells\": {\"fill\": {\"color\": \"#EBF0F8\"}, \"line\": {\"color\": \"white\"}}, \"header\": {\"fill\": {\"color\": \"#C8D4E3\"}, \"line\": {\"color\": \"white\"}}, \"type\": \"table\"}]}, \"layout\": {\"annotationdefaults\": {\"arrowcolor\": \"#2a3f5f\", \"arrowhead\": 0, \"arrowwidth\": 1}, \"autotypenumbers\": \"strict\", \"coloraxis\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"colorscale\": {\"diverging\": [[0, \"#8e0152\"], [0.1, \"#c51b7d\"], [0.2, \"#de77ae\"], [0.3, \"#f1b6da\"], [0.4, \"#fde0ef\"], [0.5, \"#f7f7f7\"], [0.6, \"#e6f5d0\"], [0.7, \"#b8e186\"], [0.8, \"#7fbc41\"], [0.9, \"#4d9221\"], [1, \"#276419\"]], \"sequential\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"sequentialminus\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]]}, \"colorway\": [\"#636efa\", \"#EF553B\", \"#00cc96\", \"#ab63fa\", \"#FFA15A\", \"#19d3f3\", \"#FF6692\", \"#B6E880\", \"#FF97FF\", \"#FECB52\"], \"font\": {\"color\": \"#2a3f5f\"}, \"geo\": {\"bgcolor\": \"white\", \"lakecolor\": \"white\", \"landcolor\": \"#E5ECF6\", \"showlakes\": true, \"showland\": true, \"subunitcolor\": \"white\"}, \"hoverlabel\": {\"align\": \"left\"}, \"hovermode\": \"closest\", \"mapbox\": {\"style\": \"light\"}, \"paper_bgcolor\": \"white\", \"plot_bgcolor\": \"#E5ECF6\", \"polar\": {\"angularaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"radialaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"scene\": {\"xaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"yaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"zaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}}, \"shapedefaults\": {\"line\": {\"color\": \"#2a3f5f\"}}, \"ternary\": {\"aaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"baxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"caxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"title\": {\"x\": 0.05}, \"xaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}, \"yaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}}}, \"title\": {\"text\": \"aceleraci\\u00f3n con respecto a la distancia\"}, \"xaxis\": {\"title\": {\"text\": \"s[m]\"}}, \"yaxis\": {\"title\": {\"text\": \"[m/s^2]\"}}},                        {\"responsive\": true}                    ).then(function(){\n",
       "                            \n",
       "var gd = document.getElementById('aaa6a693-3145-4016-8b8b-5408cf4b0515');\n",
       "var x = new MutationObserver(function (mutations, observer) {{\n",
       "        var display = window.getComputedStyle(gd).display;\n",
       "        if (!display || display === 'none') {{\n",
       "            console.log([gd, 'removed!']);\n",
       "            Plotly.purge(gd);\n",
       "            observer.disconnect();\n",
       "        }}\n",
       "}});\n",
       "\n",
       "// Listen for the removal of the full notebook cells\n",
       "var notebookContainer = gd.closest('#notebook-container');\n",
       "if (notebookContainer) {{\n",
       "    x.observe(notebookContainer, {childList: true});\n",
       "}}\n",
       "\n",
       "// Listen for the clearing of the current output cell\n",
       "var outputEl = gd.closest('.output');\n",
       "if (outputEl) {{\n",
       "    x.observe(outputEl, {childList: true});\n",
       "}}\n",
       "\n",
       "                        })                };                });            </script>        </div>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "#datos\n",
    "R=100 #[m]\n",
    "s=np.arange(0,R*np.pi,1) #creando lista numérica\n",
    "at=1.55 #[m/s^2]\n",
    "#análisis \n",
    "vt=np.sqrt(2*(1.55*s+312.5)) #velocidad tangencial\n",
    "an=(vt**2)/R\n",
    "aa=np.sqrt((at**2)+(an**2))\n",
    "#plot\n",
    "fig=go.Figure()\n",
    "\n",
    "fig.add_trace(go.Scatter(x=s, y=an, \n",
    "                         mode='lines', \n",
    "                         name='a normal'))\n",
    "fig.add_trace(go.Scatter(x=s, y=aa, \n",
    "                         mode='lines', \n",
    "                         name='a total'))\n",
    "fig.add_hline(y=at)\n",
    "fig.add_hline(y=0)\n",
    "\n",
    "fig.update_layout(title='aceleración con respecto a la distancia recorrida',\n",
    "                   xaxis_title='s[m]',\n",
    "                   yaxis_title='[m/s^2]')\n",
    "fig.show()"
   ]
  },
  {
   "cell_type": "markdown",
   "metadata": {},
   "source": [
    "## coordenadas polares (radial transversal)\n",
    "\n",
    "![title](E-rectM_2-141.png)\n",
    "\n",
    "> La posición radial de la partícula de fluido P en una bomba centrífuga con álabe radiales es aproximadamente $r=r_{0}cos(h)Kt$ donde $t$ es tiempo y $K=\\dot{\\theta}$ es la variación constante angular a la cual gira la bomba. <br> Cuando la bomba gira a 1200[rpm], la distancia recorrida es de 10[cm] y el cilindro de alimentación tiene un radio de 2[cm]. Cuál es la variación d ela velocidad de la partícula de fluido mientras se encuentra en la bomba. \n",
    "\n",
    "Por lo que se tiene para las fuerzas en el eje transversal $$\\Sigma F e_{\\theta}=2*\\dot{r}\\dot{\\theta}*m = N$$\n",
    "<br>Y en el eje radial se tiene $$\\Sigma F e_{r}=0=\\ddot{r}-\\dot{r}*\\dot{\\theta}^2$$\n",
    "\n",
    "La velocidad de la partícula que se encuentra en el eje radial $$v_r=\\dot{r}=r_{0}sinh(K)$$\n",
    "\n",
    "La velocidad de la partícula en el eje transversal $$v_{\\theta}=r*\\dot{\\theta}$$\n",
    "\n",
    "Y las aceleraciones $$\\vec{a}=corriolis+euler+centripeta+radial=2*\\dot{r}*\\dot{\\theta}\\vec{e_{\\theta}}+r*\\ddot{r}\\vec{e_{\\theta}}-r*\\dot{\\theta}^2\\vec{e_{r}}+\\ddot{r}\\vec{e_{r}}$$\n",
    "\n",
    "**La partícula es impulsada por la fuerza normal del álabe de la bomba.**\n",
    "\n",
    "**La fuerza de expulsión (generada) es debido a la aceleración centrípeta.**"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 58,
   "metadata": {},
   "outputs": [
    {
     "data": {
      "application/vnd.plotly.v1+json": {
       "config": {
        "plotlyServerURL": "https://plot.ly"
       },
       "data": [
        {
         "mode": "lines",
         "name": "vel radial",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          3.758842716698643e+52,
          3.9467848525335755e+52,
          4.134726988368508e+52,
          4.3226691242034405e+52,
          4.5106112600383724e+52,
          4.698553395873305e+52,
          4.886495531708237e+52,
          5.07443766754317e+52,
          5.262379803378102e+52,
          5.450321939213035e+52,
          5.638264075047967e+52,
          5.826206210882899e+52,
          6.014148346717832e+52,
          6.202090482552765e+52,
          6.390032618387697e+52,
          6.577974754222629e+52,
          6.765916890057562e+52,
          6.953859025892494e+52,
          7.141801161727425e+52,
          7.329743297562358e+52,
          7.51768543339729e+52,
          7.705627569232223e+52,
          7.893569705067155e+52,
          8.081511840902087e+52,
          8.26945397673702e+52,
          8.457396112571952e+52,
          8.645338248406884e+52,
          8.833280384241817e+52,
          9.021222520076749e+52,
          9.209164655911681e+52,
          9.397106791746614e+52,
          9.585048927581546e+52,
          9.772991063416478e+52,
          9.96093319925141e+52,
          1.0148875335086344e+53,
          1.0336817470921276e+53,
          1.0524759606756208e+53,
          1.071270174259114e+53,
          1.0900643878426072e+53,
          1.1088586014261006e+53,
          1.1276528150095938e+53,
          1.146447028593087e+53,
          1.1652412421765802e+53,
          1.1840354557600734e+53,
          1.2028296693435666e+53,
          1.22162388292706e+53,
          1.2404180965105532e+53,
          1.2592123100940463e+53,
          1.2780065236775395e+53,
          1.2968007372610327e+53,
          1.3155949508445261e+53,
          1.3343891644280193e+53,
          1.3531833780115125e+53,
          1.3719775915950057e+53,
          1.390771805178499e+53,
          1.4095660187619921e+53,
          1.4283602323454855e+53,
          1.4471544459289787e+53,
          1.465948659512472e+53,
          1.484742873095965e+53,
          1.5035370866794583e+53,
          1.5223313002629517e+53,
          1.541125513846445e+53,
          1.559919727429938e+53,
          1.5787139410134313e+53,
          1.5975081545969245e+53,
          1.6163023681804177e+53,
          1.635096581763911e+53,
          1.6538907953474043e+53,
          1.6726850089308975e+53,
          1.6914792225143907e+53,
          1.7102734360978839e+53,
          1.7290676496813773e+53,
          1.7478618632648705e+53,
          1.7666560768483636e+53,
          1.7854502904318568e+53,
          1.80424450401535e+53,
          1.8230387175988432e+53,
          1.8418329311823366e+53,
          1.8606271447658298e+53
         ]
        },
        {
         "mode": "lines",
         "name": "vel tang",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          2.5132741228718345,
          2.6389378290154264,
          2.7646015351590183,
          2.89026524130261,
          3.015928947446202,
          3.1415926535897936,
          3.2672563597333855,
          3.3929200658769774,
          3.5185837720205693,
          3.644247478164161,
          3.769911184307753,
          3.8955748904513445,
          4.021238596594937,
          4.146902302738529,
          4.272566008882121,
          4.398229715025712,
          4.523893421169304,
          4.649557127312896,
          4.775220833456488,
          4.90088453960008,
          5.026548245743672,
          5.1522119518872636,
          5.2778756580308555,
          5.403539364174447,
          5.529203070318039,
          5.654866776461631,
          5.780530482605223,
          5.906194188748815,
          6.031857894892406,
          6.157521601035998,
          6.28318530717959,
          6.408849013323182,
          6.534512719466774,
          6.6601764256103655,
          6.785840131753957,
          6.911503837897549,
          7.037167544041141,
          7.162831250184733,
          7.288494956328325,
          7.414158662471917,
          7.539822368615509,
          7.665486074759101,
          7.791149780902692,
          7.916813487046284,
          8.042477193189876,
          8.168140899333467,
          8.29380460547706,
          8.419468311620651,
          8.545132017764242,
          8.670795723907835,
          8.796459430051426,
          8.922123136195019,
          9.04778684233861,
          9.173450548482203,
          9.299114254625794,
          9.424777960769386,
          9.550441666912977,
          9.67610537305657,
          9.801769079200161,
          9.927432785343754,
          10.053096491487345,
          10.178760197630938,
          10.304423903774529,
          10.43008760991812,
          10.555751316061713,
          10.681415022205304,
          10.807078728348896,
          10.932742434492488,
          11.05840614063608,
          11.184069846779671,
          11.309733552923264,
          11.435397259066855,
          11.561060965210448,
          11.686724671354039,
          11.812388377497632,
          11.938052083641223,
          12.063715789784814,
          12.189379495928407,
          12.315043202071998,
          12.44070690821559
         ]
        },
        {
         "mode": "lines",
         "name": "vel total",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          3.758842716698643e+52,
          3.9467848525335755e+52,
          4.134726988368508e+52,
          4.3226691242034405e+52,
          4.5106112600383724e+52,
          4.698553395873305e+52,
          4.886495531708237e+52,
          5.07443766754317e+52,
          5.262379803378102e+52,
          5.450321939213035e+52,
          5.638264075047967e+52,
          5.826206210882899e+52,
          6.014148346717832e+52,
          6.202090482552765e+52,
          6.390032618387697e+52,
          6.577974754222629e+52,
          6.765916890057562e+52,
          6.953859025892494e+52,
          7.141801161727425e+52,
          7.329743297562358e+52,
          7.51768543339729e+52,
          7.705627569232223e+52,
          7.893569705067155e+52,
          8.081511840902087e+52,
          8.26945397673702e+52,
          8.457396112571952e+52,
          8.645338248406884e+52,
          8.833280384241817e+52,
          9.021222520076749e+52,
          9.209164655911681e+52,
          9.397106791746614e+52,
          9.585048927581546e+52,
          9.772991063416478e+52,
          9.96093319925141e+52,
          1.0148875335086344e+53,
          1.0336817470921276e+53,
          1.0524759606756208e+53,
          1.071270174259114e+53,
          1.0900643878426072e+53,
          1.1088586014261006e+53,
          1.1276528150095938e+53,
          1.146447028593087e+53,
          1.1652412421765802e+53,
          1.1840354557600734e+53,
          1.2028296693435666e+53,
          1.22162388292706e+53,
          1.2404180965105532e+53,
          1.2592123100940463e+53,
          1.2780065236775395e+53,
          1.2968007372610327e+53,
          1.3155949508445261e+53,
          1.3343891644280193e+53,
          1.3531833780115125e+53,
          1.3719775915950057e+53,
          1.390771805178499e+53,
          1.4095660187619921e+53,
          1.4283602323454855e+53,
          1.4471544459289787e+53,
          1.465948659512472e+53,
          1.484742873095965e+53,
          1.5035370866794583e+53,
          1.5223313002629517e+53,
          1.541125513846445e+53,
          1.559919727429938e+53,
          1.5787139410134313e+53,
          1.5975081545969245e+53,
          1.6163023681804177e+53,
          1.635096581763911e+53,
          1.6538907953474043e+53,
          1.6726850089308975e+53,
          1.6914792225143907e+53,
          1.7102734360978839e+53,
          1.7290676496813773e+53,
          1.7478618632648705e+53,
          1.7666560768483636e+53,
          1.7854502904318568e+53,
          1.80424450401535e+53,
          1.8230387175988432e+53,
          1.8418329311823366e+53,
          1.8606271447658298e+53
         ]
        }
       ],
       "layout": {
        "autosize": true,
        "template": {
         "data": {
          "bar": [
           {
            "error_x": {
             "color": "#2a3f5f"
            },
            "error_y": {
             "color": "#2a3f5f"
            },
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "bar"
           }
          ],
          "barpolar": [
           {
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "barpolar"
           }
          ],
          "carpet": [
           {
            "aaxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "baxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "type": "carpet"
           }
          ],
          "choropleth": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "choropleth"
           }
          ],
          "contour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "contour"
           }
          ],
          "contourcarpet": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "contourcarpet"
           }
          ],
          "heatmap": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmap"
           }
          ],
          "heatmapgl": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmapgl"
           }
          ],
          "histogram": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "histogram"
           }
          ],
          "histogram2d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2d"
           }
          ],
          "histogram2dcontour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2dcontour"
           }
          ],
          "mesh3d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "mesh3d"
           }
          ],
          "parcoords": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "parcoords"
           }
          ],
          "pie": [
           {
            "automargin": true,
            "type": "pie"
           }
          ],
          "scatter": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter"
           }
          ],
          "scatter3d": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter3d"
           }
          ],
          "scattercarpet": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattercarpet"
           }
          ],
          "scattergeo": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergeo"
           }
          ],
          "scattergl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergl"
           }
          ],
          "scattermapbox": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattermapbox"
           }
          ],
          "scatterpolar": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolar"
           }
          ],
          "scatterpolargl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolargl"
           }
          ],
          "scatterternary": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterternary"
           }
          ],
          "surface": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "surface"
           }
          ],
          "table": [
           {
            "cells": {
             "fill": {
              "color": "#EBF0F8"
             },
             "line": {
              "color": "white"
             }
            },
            "header": {
             "fill": {
              "color": "#C8D4E3"
             },
             "line": {
              "color": "white"
             }
            },
            "type": "table"
           }
          ]
         },
         "layout": {
          "annotationdefaults": {
           "arrowcolor": "#2a3f5f",
           "arrowhead": 0,
           "arrowwidth": 1
          },
          "autotypenumbers": "strict",
          "coloraxis": {
           "colorbar": {
            "outlinewidth": 0,
            "ticks": ""
           }
          },
          "colorscale": {
           "diverging": [
            [
             0,
             "#8e0152"
            ],
            [
             0.1,
             "#c51b7d"
            ],
            [
             0.2,
             "#de77ae"
            ],
            [
             0.3,
             "#f1b6da"
            ],
            [
             0.4,
             "#fde0ef"
            ],
            [
             0.5,
             "#f7f7f7"
            ],
            [
             0.6,
             "#e6f5d0"
            ],
            [
             0.7,
             "#b8e186"
            ],
            [
             0.8,
             "#7fbc41"
            ],
            [
             0.9,
             "#4d9221"
            ],
            [
             1,
             "#276419"
            ]
           ],
           "sequential": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ],
           "sequentialminus": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ]
          },
          "colorway": [
           "#636efa",
           "#EF553B",
           "#00cc96",
           "#ab63fa",
           "#FFA15A",
           "#19d3f3",
           "#FF6692",
           "#B6E880",
           "#FF97FF",
           "#FECB52"
          ],
          "font": {
           "color": "#2a3f5f"
          },
          "geo": {
           "bgcolor": "white",
           "lakecolor": "white",
           "landcolor": "#E5ECF6",
           "showlakes": true,
           "showland": true,
           "subunitcolor": "white"
          },
          "hoverlabel": {
           "align": "left"
          },
          "hovermode": "closest",
          "mapbox": {
           "style": "light"
          },
          "paper_bgcolor": "white",
          "plot_bgcolor": "#E5ECF6",
          "polar": {
           "angularaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "radialaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "scene": {
           "xaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "yaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "zaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           }
          },
          "shapedefaults": {
           "line": {
            "color": "#2a3f5f"
           }
          },
          "ternary": {
           "aaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "baxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "caxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "title": {
           "x": 0.05
          },
          "xaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          },
          "yaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          }
         }
        },
        "title": {
         "text": "velocidad con respecto a la distancia recorrida en el álabe"
        },
        "xaxis": {
         "autorange": true,
         "range": [
          0.02,
          0.09900000000000007
         ],
         "title": {
          "text": "R[m]"
         },
         "type": "linear"
        },
        "yaxis": {
         "autorange": true,
         "range": [
          -1.0336817470921277e+52,
          1.9639953194750427e+53
         ],
         "title": {
          "text": "[m/s^2]"
         },
         "type": "linear"
        }
       }
      },
      "image/png": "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AmMEhMox7s5KgAABAgQIECBAgACBJQSEyiW20SIIECBAgAABAgQIECAwRkCoHOPurAQIECBAgAABAgQIEFhCQKhcYhstggABAgQIECBAgAABAmMEhMox7s5KgAABAgQIECBAgACBJQSEyiW20SIIECBAgAABAgQIECAwRkCoHOPurAQIECBAgAABAgQIEFhCQKhcYhstggABAgQIECBAgAABAmMEhMox7s5KgAABAgQIECBAgACBJQSEyiW20SIIECBAgAABAgQIECAwRkCoHOPurAQIECBAgAABAgQIEFhCQKhcYhstggABAgT++POvJ4R///k7hdJqnNTJdSJAgAABAhMKCJUTbpopEyBAYBeBc8D7WfersPjTNhskX3n2GHOXvbNOAgQIENhHQKjcZ6+tlAABAtMJXIW6V0GvRwDsMeZ0m2DCBAgQIECgICBUKhECBAgQuK3Ap6Hy6P/4jufxbubV/50hhMrbloaJESBAgMCNBITKG22GqRAgQIDAs0CLUPkz4uPHYo8wef6/q4/OCpUqkgABAgQIlAWEyrKRFgQIECAwSOAc6t6FvNoAWtvuZ8lC5aCNd1oCBAgQmEpAqJxqu0yWAAECewlEvom1NizWthMq96o1qyVAgACBvIBQmbfTkwABAgQ6C3insjOw4QkQIECAQAMBobIBoiEIECBAoI/Ap+8q1vb/5jfK9pEyKgECBAgQGCcgVI6zd2YCBAgQKAhEwt4nATJyHptGgAABAgQIPAsIlSqCAAECBG4rEPliHqHytttoYgQIECCwuIBQufgGWx4BAgR2EejxTa09xtxlP6yTAAECBPYRECr32WsrJUCAwNICPQJgjzGX3gSLI0CAAIEtBYTKLbfdogkQILCeQOTPj7xbfatx1hO2IgIECBAgcC0gVKoMAgQIECBAgAABAgQIEEgLCJVpOh0JECBAgAABAgQIECBAQKhUAwQIECBAgAABAgQIECCQFhAq03Q6EiBAgAABAgQIECBAgIBQqQYIECBAgAABAgQIECBAIC0gVKbpdCRAgAABAgQIECBAgAABoVINECBAgAABAgQIECBAgEBaQKhM0+lIgAABAgQIECBAgAABAkKlGiBAgAABAgQIECBAgACBtIBQmabTkQABAgQIECBAgAABAgSESjVAgAABAgQIECBAgAABAmkBoTJNpyMBAgQIECBAgAABAgQICJVqgAABAgQIECBAgAABAgTSAkJlmk5HAgQIECBAgAABAgQIEBAq1QABAgQIECBAgAABAgQIpAWEyjSdjgQIECBAgAABAgQIECAgVKoBAgQIECBAgAABAgQIEEgLCJVpOh0JECBAgAABAgQIECBAQKhUAwQIECBAgAABAgQIECCQFhAq03Q6EiBAgAABAgQIECBAgIBQqQYIECBAgAABAgQIECBAIC0gVKbpdCRAgAABAgQIECBAgAABoVINECBAgAABAgQIECBAgEBaQKhM0+lIgAABAgQIECBAgAABAkKlGiBAgAABAgQIECBAgACBtIBQmabTkQABAgQIECBAgAABAgSESjVAgAABAgQIECBAgAABAmkBoTJNpyMBAgQIECBAgAABAgQICJVqgAABAgQIECBAgAABAgTSAkJlmk5HAgQIECBAgAABAgQIEBAq1QABAgQIECBAgAABAgQIpAWEyjSdjgQIECBAgAABAgQIECAgVKoBAgQIECBAgAABAgQIEEgLCJVpOh0JECBAgAABAgQIECBAQKhUAwQIECBAgAABAgQIECCQFhAq03Q6EiBAgAABAgQIECBAgIBQqQYIECBAgAABAgQIECBAIC3wHzYZOqcSCNQ9AAAAAElFTkSuQmCC",
      "text/html": [
       "<div>                            <div id=\"b094b0c0-e2c0-4a4b-a122-b100dc55586a\" class=\"plotly-graph-div\" style=\"height:525px; width:100%;\"></div>            <script type=\"text/javascript\">                require([\"plotly\"], function(Plotly) {                    window.PLOTLYENV=window.PLOTLYENV || {};                                    if (document.getElementById(\"b094b0c0-e2c0-4a4b-a122-b100dc55586a\")) {                    Plotly.newPlot(                        \"b094b0c0-e2c0-4a4b-a122-b100dc55586a\",                        [{\"mode\": \"lines\", \"name\": \"vel radial\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [3.758842716698643e+52, 3.9467848525335755e+52, 4.134726988368508e+52, 4.3226691242034405e+52, 4.5106112600383724e+52, 4.698553395873305e+52, 4.886495531708237e+52, 5.07443766754317e+52, 5.262379803378102e+52, 5.450321939213035e+52, 5.638264075047967e+52, 5.826206210882899e+52, 6.014148346717832e+52, 6.202090482552765e+52, 6.390032618387697e+52, 6.577974754222629e+52, 6.765916890057562e+52, 6.953859025892494e+52, 7.141801161727425e+52, 7.329743297562358e+52, 7.51768543339729e+52, 7.705627569232223e+52, 7.893569705067155e+52, 8.081511840902087e+52, 8.26945397673702e+52, 8.457396112571952e+52, 8.645338248406884e+52, 8.833280384241817e+52, 9.021222520076749e+52, 9.209164655911681e+52, 9.397106791746614e+52, 9.585048927581546e+52, 9.772991063416478e+52, 9.96093319925141e+52, 1.0148875335086344e+53, 1.0336817470921276e+53, 1.0524759606756208e+53, 1.071270174259114e+53, 1.0900643878426072e+53, 1.1088586014261006e+53, 1.1276528150095938e+53, 1.146447028593087e+53, 1.1652412421765802e+53, 1.1840354557600734e+53, 1.2028296693435666e+53, 1.22162388292706e+53, 1.2404180965105532e+53, 1.2592123100940463e+53, 1.2780065236775395e+53, 1.2968007372610327e+53, 1.3155949508445261e+53, 1.3343891644280193e+53, 1.3531833780115125e+53, 1.3719775915950057e+53, 1.390771805178499e+53, 1.4095660187619921e+53, 1.4283602323454855e+53, 1.4471544459289787e+53, 1.465948659512472e+53, 1.484742873095965e+53, 1.5035370866794583e+53, 1.5223313002629517e+53, 1.541125513846445e+53, 1.559919727429938e+53, 1.5787139410134313e+53, 1.5975081545969245e+53, 1.6163023681804177e+53, 1.635096581763911e+53, 1.6538907953474043e+53, 1.6726850089308975e+53, 1.6914792225143907e+53, 1.7102734360978839e+53, 1.7290676496813773e+53, 1.7478618632648705e+53, 1.7666560768483636e+53, 1.7854502904318568e+53, 1.80424450401535e+53, 1.8230387175988432e+53, 1.8418329311823366e+53, 1.8606271447658298e+53]}, {\"mode\": \"lines\", \"name\": \"vel tang\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [2.5132741228718345, 2.6389378290154264, 2.7646015351590183, 2.89026524130261, 3.015928947446202, 3.1415926535897936, 3.2672563597333855, 3.3929200658769774, 3.5185837720205693, 3.644247478164161, 3.769911184307753, 3.8955748904513445, 4.021238596594937, 4.146902302738529, 4.272566008882121, 4.398229715025712, 4.523893421169304, 4.649557127312896, 4.775220833456488, 4.90088453960008, 5.026548245743672, 5.1522119518872636, 5.2778756580308555, 5.403539364174447, 5.529203070318039, 5.654866776461631, 5.780530482605223, 5.906194188748815, 6.031857894892406, 6.157521601035998, 6.28318530717959, 6.408849013323182, 6.534512719466774, 6.6601764256103655, 6.785840131753957, 6.911503837897549, 7.037167544041141, 7.162831250184733, 7.288494956328325, 7.414158662471917, 7.539822368615509, 7.665486074759101, 7.791149780902692, 7.916813487046284, 8.042477193189876, 8.168140899333467, 8.29380460547706, 8.419468311620651, 8.545132017764242, 8.670795723907835, 8.796459430051426, 8.922123136195019, 9.04778684233861, 9.173450548482203, 9.299114254625794, 9.424777960769386, 9.550441666912977, 9.67610537305657, 9.801769079200161, 9.927432785343754, 10.053096491487345, 10.178760197630938, 10.304423903774529, 10.43008760991812, 10.555751316061713, 10.681415022205304, 10.807078728348896, 10.932742434492488, 11.05840614063608, 11.184069846779671, 11.309733552923264, 11.435397259066855, 11.561060965210448, 11.686724671354039, 11.812388377497632, 11.938052083641223, 12.063715789784814, 12.189379495928407, 12.315043202071998, 12.44070690821559]}, {\"mode\": \"lines\", \"name\": \"vel total\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [3.758842716698643e+52, 3.9467848525335755e+52, 4.134726988368508e+52, 4.3226691242034405e+52, 4.5106112600383724e+52, 4.698553395873305e+52, 4.886495531708237e+52, 5.07443766754317e+52, 5.262379803378102e+52, 5.450321939213035e+52, 5.638264075047967e+52, 5.826206210882899e+52, 6.014148346717832e+52, 6.202090482552765e+52, 6.390032618387697e+52, 6.577974754222629e+52, 6.765916890057562e+52, 6.953859025892494e+52, 7.141801161727425e+52, 7.329743297562358e+52, 7.51768543339729e+52, 7.705627569232223e+52, 7.893569705067155e+52, 8.081511840902087e+52, 8.26945397673702e+52, 8.457396112571952e+52, 8.645338248406884e+52, 8.833280384241817e+52, 9.021222520076749e+52, 9.209164655911681e+52, 9.397106791746614e+52, 9.585048927581546e+52, 9.772991063416478e+52, 9.96093319925141e+52, 1.0148875335086344e+53, 1.0336817470921276e+53, 1.0524759606756208e+53, 1.071270174259114e+53, 1.0900643878426072e+53, 1.1088586014261006e+53, 1.1276528150095938e+53, 1.146447028593087e+53, 1.1652412421765802e+53, 1.1840354557600734e+53, 1.2028296693435666e+53, 1.22162388292706e+53, 1.2404180965105532e+53, 1.2592123100940463e+53, 1.2780065236775395e+53, 1.2968007372610327e+53, 1.3155949508445261e+53, 1.3343891644280193e+53, 1.3531833780115125e+53, 1.3719775915950057e+53, 1.390771805178499e+53, 1.4095660187619921e+53, 1.4283602323454855e+53, 1.4471544459289787e+53, 1.465948659512472e+53, 1.484742873095965e+53, 1.5035370866794583e+53, 1.5223313002629517e+53, 1.541125513846445e+53, 1.559919727429938e+53, 1.5787139410134313e+53, 1.5975081545969245e+53, 1.6163023681804177e+53, 1.635096581763911e+53, 1.6538907953474043e+53, 1.6726850089308975e+53, 1.6914792225143907e+53, 1.7102734360978839e+53, 1.7290676496813773e+53, 1.7478618632648705e+53, 1.7666560768483636e+53, 1.7854502904318568e+53, 1.80424450401535e+53, 1.8230387175988432e+53, 1.8418329311823366e+53, 1.8606271447658298e+53]}],                        {\"template\": {\"data\": {\"bar\": [{\"error_x\": {\"color\": \"#2a3f5f\"}, \"error_y\": {\"color\": \"#2a3f5f\"}, \"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"bar\"}], \"barpolar\": [{\"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"barpolar\"}], \"carpet\": [{\"aaxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"baxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"type\": \"carpet\"}], \"choropleth\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"choropleth\"}], \"contour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"contour\"}], \"contourcarpet\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"contourcarpet\"}], \"heatmap\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmap\"}], \"heatmapgl\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmapgl\"}], \"histogram\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"histogram\"}], \"histogram2d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2d\"}], \"histogram2dcontour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2dcontour\"}], \"mesh3d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"mesh3d\"}], \"parcoords\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"parcoords\"}], \"pie\": [{\"automargin\": true, \"type\": \"pie\"}], \"scatter\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter\"}], \"scatter3d\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter3d\"}], \"scattercarpet\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattercarpet\"}], \"scattergeo\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergeo\"}], \"scattergl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergl\"}], \"scattermapbox\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattermapbox\"}], \"scatterpolar\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolar\"}], \"scatterpolargl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolargl\"}], \"scatterternary\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterternary\"}], \"surface\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"surface\"}], \"table\": [{\"cells\": {\"fill\": {\"color\": \"#EBF0F8\"}, \"line\": {\"color\": \"white\"}}, \"header\": {\"fill\": {\"color\": \"#C8D4E3\"}, \"line\": {\"color\": \"white\"}}, \"type\": \"table\"}]}, \"layout\": {\"annotationdefaults\": {\"arrowcolor\": \"#2a3f5f\", \"arrowhead\": 0, \"arrowwidth\": 1}, \"autotypenumbers\": \"strict\", \"coloraxis\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"colorscale\": {\"diverging\": [[0, \"#8e0152\"], [0.1, \"#c51b7d\"], [0.2, \"#de77ae\"], [0.3, \"#f1b6da\"], [0.4, \"#fde0ef\"], [0.5, \"#f7f7f7\"], [0.6, \"#e6f5d0\"], [0.7, \"#b8e186\"], [0.8, \"#7fbc41\"], [0.9, \"#4d9221\"], [1, \"#276419\"]], \"sequential\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"sequentialminus\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]]}, \"colorway\": [\"#636efa\", \"#EF553B\", \"#00cc96\", \"#ab63fa\", \"#FFA15A\", \"#19d3f3\", \"#FF6692\", \"#B6E880\", \"#FF97FF\", \"#FECB52\"], \"font\": {\"color\": \"#2a3f5f\"}, \"geo\": {\"bgcolor\": \"white\", \"lakecolor\": \"white\", \"landcolor\": \"#E5ECF6\", \"showlakes\": true, \"showland\": true, \"subunitcolor\": \"white\"}, \"hoverlabel\": {\"align\": \"left\"}, \"hovermode\": \"closest\", \"mapbox\": {\"style\": \"light\"}, \"paper_bgcolor\": \"white\", \"plot_bgcolor\": \"#E5ECF6\", \"polar\": {\"angularaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"radialaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"scene\": {\"xaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"yaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"zaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}}, \"shapedefaults\": {\"line\": {\"color\": \"#2a3f5f\"}}, \"ternary\": {\"aaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"baxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"caxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"title\": {\"x\": 0.05}, \"xaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}, \"yaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}}}, \"title\": {\"text\": \"velocidad con respecto a la distancia recorrida en el \\u00e1labe\"}, \"xaxis\": {\"title\": {\"text\": \"R[m]\"}}, \"yaxis\": {\"title\": {\"text\": \"[m/s^2]\"}}},                        {\"responsive\": true}                    ).then(function(){\n",
       "                            \n",
       "var gd = document.getElementById('b094b0c0-e2c0-4a4b-a122-b100dc55586a');\n",
       "var x = new MutationObserver(function (mutations, observer) {{\n",
       "        var display = window.getComputedStyle(gd).display;\n",
       "        if (!display || display === 'none') {{\n",
       "            console.log([gd, 'removed!']);\n",
       "            Plotly.purge(gd);\n",
       "            observer.disconnect();\n",
       "        }}\n",
       "}});\n",
       "\n",
       "// Listen for the removal of the full notebook cells\n",
       "var notebookContainer = gd.closest('#notebook-container');\n",
       "if (notebookContainer) {{\n",
       "    x.observe(notebookContainer, {childList: true});\n",
       "}}\n",
       "\n",
       "// Listen for the clearing of the current output cell\n",
       "var outputEl = gd.closest('.output');\n",
       "if (outputEl) {{\n",
       "    x.observe(outputEl, {childList: true});\n",
       "}}\n",
       "\n",
       "                        })                };                });            </script>        </div>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    },
    {
     "data": {
      "application/vnd.plotly.v1+json": {
       "config": {
        "plotlyServerURL": "https://plot.ly"
       },
       "data": [
        {
         "mode": "lines",
         "name": "acc radial",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          5.935726499157057e+56,
          6.232512824114911e+56,
          6.529299149072764e+56,
          6.826085474030618e+56,
          7.12287179898847e+56,
          7.419658123946323e+56,
          7.716444448904175e+56,
          8.01323077386203e+56,
          8.310017098819882e+56,
          8.606803423777736e+56,
          8.903589748735589e+56,
          9.200376073693442e+56,
          9.497162398651296e+56,
          9.79394872360915e+56,
          1.0090735048567003e+57,
          1.0387521373524855e+57,
          1.068430769848271e+57,
          1.0981094023440562e+57,
          1.1277880348398415e+57,
          1.1574666673356269e+57,
          1.1871452998314122e+57,
          1.2168239323271976e+57,
          1.2465025648229828e+57,
          1.2761811973187681e+57,
          1.3058598298145535e+57,
          1.3355384623103386e+57,
          1.3652170948061239e+57,
          1.3948957273019093e+57,
          1.4245743597976946e+57,
          1.4542529922934798e+57,
          1.4839316247892652e+57,
          1.5136102572850505e+57,
          1.5432888897808358e+57,
          1.572967522276621e+57,
          1.6026461547724066e+57,
          1.632324787268192e+57,
          1.662003419763977e+57,
          1.6916820522597624e+57,
          1.7213606847555476e+57,
          1.7510393172513332e+57,
          1.7807179497471185e+57,
          1.8103965822429038e+57,
          1.840075214738689e+57,
          1.8697538472344743e+57,
          1.8994324797302595e+57,
          1.929111112226045e+57,
          1.9587897447218304e+57,
          1.9884683772176156e+57,
          2.018147009713401e+57,
          2.047825642209186e+57,
          2.0775042747049718e+57,
          2.107182907200757e+57,
          2.1368615396965423e+57,
          2.1665401721923275e+57,
          2.1962188046881128e+57,
          2.225897437183898e+57,
          2.2555760696796836e+57,
          2.285254702175469e+57,
          2.314933334671254e+57,
          2.3446119671670394e+57,
          2.3742905996628247e+57,
          2.4039692321586103e+57,
          2.4336478646543955e+57,
          2.4633264971501808e+57,
          2.493005129645966e+57,
          2.5226837621417513e+57,
          2.5523623946375365e+57,
          2.5820410271333218e+57,
          2.611719659629107e+57,
          2.6413982921248923e+57,
          2.6710769246206776e+57,
          2.700755557116463e+57,
          2.7304341896122484e+57,
          2.7601128221080337e+57,
          2.789791454603819e+57,
          2.8194700870996042e+57,
          2.8491487195953895e+57,
          2.8788273520911747e+57,
          2.9085059845869603e+57,
          2.9381846170827456e+57
         ]
        },
        {
         "mode": "lines",
         "name": "acc corriolis",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          9.447002131823966e+54,
          9.919352238415165e+54,
          1.0391702345006364e+55,
          1.0864052451597563e+55,
          1.133640255818876e+55,
          1.180875266477996e+55,
          1.2281102771371159e+55,
          1.2753452877962357e+55,
          1.3225802984553556e+55,
          1.3698153091144757e+55,
          1.4170503197735953e+55,
          1.464285330432715e+55,
          1.5115203410918352e+55,
          1.5587553517509554e+55,
          1.605990362410075e+55,
          1.6532253730691948e+55,
          1.700460383728315e+55,
          1.7476953943874345e+55,
          1.7949304050465543e+55,
          1.8421654157056745e+55,
          1.8894004263647943e+55,
          1.9366354370239142e+55,
          1.983870447683034e+55,
          2.031105458342154e+55,
          2.0783404690012737e+55,
          2.1255754796603936e+55,
          2.1728104903195134e+55,
          2.2200455009786335e+55,
          2.267280511637753e+55,
          2.314515522296873e+55,
          2.361750532955993e+55,
          2.4089855436151127e+55,
          2.456220554274233e+55,
          2.5034555649333524e+55,
          2.5506905755924725e+55,
          2.5979255862515926e+55,
          2.645160596910712e+55,
          2.692395607569832e+55,
          2.739630618228952e+55,
          2.786865628888072e+55,
          2.8341006395471916e+55,
          2.8813356502063117e+55,
          2.9285706608654313e+55,
          2.9758056715245514e+55,
          3.023040682183671e+55,
          3.070275692842791e+55,
          3.117510703501911e+55,
          3.164745714161031e+55,
          3.2119807248201504e+55,
          3.2592157354792705e+55,
          3.3064507461383907e+55,
          3.35368575679751e+55,
          3.4009207674566304e+55,
          3.44815577811575e+55,
          3.4953907887748695e+55,
          3.5426257994339896e+55,
          3.58986081009311e+55,
          3.6370958207522293e+55,
          3.6843308314113495e+55,
          3.731565842070469e+55,
          3.778800852729589e+55,
          3.8260358633887093e+55,
          3.873270874047829e+55,
          3.920505884706949e+55,
          3.9677408953660686e+55,
          4.014975906025188e+55,
          4.0622109166843083e+55,
          4.1094459273434284e+55,
          4.156680938002548e+55,
          4.203915948661668e+55,
          4.2511509593207877e+55,
          4.298385969979907e+55,
          4.345620980639028e+55,
          4.3928559912981475e+55,
          4.4400910019572676e+55,
          4.487326012616387e+55,
          4.534561023275507e+55,
          4.581796033934627e+55,
          4.629031044593747e+55,
          4.6762660552528666e+55
         ]
        },
        {
         "mode": "lines",
         "name": "acc centrípeta",
         "type": "scatter",
         "x": [
          0.02,
          0.021,
          0.022000000000000002,
          0.023000000000000003,
          0.024000000000000004,
          0.025000000000000005,
          0.026000000000000006,
          0.027000000000000007,
          0.028000000000000008,
          0.02900000000000001,
          0.03000000000000001,
          0.03100000000000001,
          0.032000000000000015,
          0.033000000000000015,
          0.034000000000000016,
          0.03500000000000002,
          0.03600000000000002,
          0.03700000000000002,
          0.03800000000000002,
          0.03900000000000002,
          0.04000000000000002,
          0.04100000000000002,
          0.04200000000000002,
          0.043000000000000024,
          0.044000000000000025,
          0.045000000000000026,
          0.04600000000000003,
          0.04700000000000003,
          0.04800000000000003,
          0.04900000000000003,
          0.05000000000000003,
          0.05100000000000003,
          0.05200000000000003,
          0.05300000000000003,
          0.054000000000000034,
          0.055000000000000035,
          0.056000000000000036,
          0.05700000000000004,
          0.05800000000000004,
          0.05900000000000004,
          0.06000000000000004,
          0.06100000000000004,
          0.06200000000000004,
          0.06300000000000004,
          0.06400000000000004,
          0.06500000000000004,
          0.06600000000000004,
          0.06700000000000005,
          0.06800000000000005,
          0.06900000000000005,
          0.07000000000000005,
          0.07100000000000005,
          0.07200000000000005,
          0.07300000000000005,
          0.07400000000000005,
          0.07500000000000005,
          0.07600000000000005,
          0.07700000000000005,
          0.07800000000000006,
          0.07900000000000006,
          0.08000000000000006,
          0.08100000000000006,
          0.08200000000000006,
          0.08300000000000006,
          0.08400000000000006,
          0.08500000000000006,
          0.08600000000000006,
          0.08700000000000006,
          0.08800000000000006,
          0.08900000000000007,
          0.09000000000000007,
          0.09100000000000007,
          0.09200000000000007,
          0.09300000000000007,
          0.09400000000000007,
          0.09500000000000007,
          0.09600000000000007,
          0.09700000000000007,
          0.09800000000000007,
          0.09900000000000007
         ],
         "y": [
          315.82734083485946,
          331.61870787660246,
          347.41007491834546,
          363.2014419600884,
          378.9928090018314,
          394.7841760435744,
          410.5755430853174,
          426.36691012706035,
          442.15827716880335,
          457.94964421054635,
          473.74101125228935,
          489.5323782940323,
          505.32374533577536,
          521.1151123775184,
          536.9064794192614,
          552.6978464610044,
          568.4892135027474,
          584.2805805444902,
          600.0719475862333,
          615.8633146279763,
          631.6546816697193,
          647.4460487114623,
          663.2374157532053,
          679.0287827949483,
          694.8201498366913,
          710.6115168784341,
          726.4028839201771,
          742.1942509619201,
          757.9856180036631,
          773.7769850454061,
          789.5683520871492,
          805.3597191288922,
          821.1510861706352,
          836.942453212378,
          852.733820254121,
          868.525187295864,
          884.316554337607,
          900.10792137935,
          915.899288421093,
          931.690655462836,
          947.482022504579,
          963.2733895463219,
          979.0647565880649,
          994.8561236298079,
          1010.6474906715509,
          1026.4388577132938,
          1042.230224755037,
          1058.0215917967798,
          1073.812958838523,
          1089.6043258802658,
          1105.395692922009,
          1121.1870599637518,
          1136.978427005495,
          1152.7697940472378,
          1168.5611610889807,
          1184.3525281307238,
          1200.1438951724667,
          1215.9352622142098,
          1231.7266292559527,
          1247.5179962976958,
          1263.3093633394387,
          1279.1007303811816,
          1294.8920974229247,
          1310.6834644646676,
          1326.4748315064107,
          1342.2661985481536,
          1358.0575655898967,
          1373.8489326316396,
          1389.6402996733827,
          1405.4316667151256,
          1421.2230337568685,
          1437.0144007986116,
          1452.8057678403545,
          1468.5971348820976,
          1484.3885019238405,
          1500.1798689655836,
          1515.9712360073265,
          1531.7626030490694,
          1547.5539700908125,
          1563.3453371325554
         ]
        }
       ],
       "layout": {
        "autosize": true,
        "template": {
         "data": {
          "bar": [
           {
            "error_x": {
             "color": "#2a3f5f"
            },
            "error_y": {
             "color": "#2a3f5f"
            },
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "bar"
           }
          ],
          "barpolar": [
           {
            "marker": {
             "line": {
              "color": "#E5ECF6",
              "width": 0.5
             }
            },
            "type": "barpolar"
           }
          ],
          "carpet": [
           {
            "aaxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "baxis": {
             "endlinecolor": "#2a3f5f",
             "gridcolor": "white",
             "linecolor": "white",
             "minorgridcolor": "white",
             "startlinecolor": "#2a3f5f"
            },
            "type": "carpet"
           }
          ],
          "choropleth": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "choropleth"
           }
          ],
          "contour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "contour"
           }
          ],
          "contourcarpet": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "contourcarpet"
           }
          ],
          "heatmap": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmap"
           }
          ],
          "heatmapgl": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "heatmapgl"
           }
          ],
          "histogram": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "histogram"
           }
          ],
          "histogram2d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2d"
           }
          ],
          "histogram2dcontour": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "histogram2dcontour"
           }
          ],
          "mesh3d": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "type": "mesh3d"
           }
          ],
          "parcoords": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "parcoords"
           }
          ],
          "pie": [
           {
            "automargin": true,
            "type": "pie"
           }
          ],
          "scatter": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter"
           }
          ],
          "scatter3d": [
           {
            "line": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatter3d"
           }
          ],
          "scattercarpet": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattercarpet"
           }
          ],
          "scattergeo": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergeo"
           }
          ],
          "scattergl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattergl"
           }
          ],
          "scattermapbox": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scattermapbox"
           }
          ],
          "scatterpolar": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolar"
           }
          ],
          "scatterpolargl": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterpolargl"
           }
          ],
          "scatterternary": [
           {
            "marker": {
             "colorbar": {
              "outlinewidth": 0,
              "ticks": ""
             }
            },
            "type": "scatterternary"
           }
          ],
          "surface": [
           {
            "colorbar": {
             "outlinewidth": 0,
             "ticks": ""
            },
            "colorscale": [
             [
              0,
              "#0d0887"
             ],
             [
              0.1111111111111111,
              "#46039f"
             ],
             [
              0.2222222222222222,
              "#7201a8"
             ],
             [
              0.3333333333333333,
              "#9c179e"
             ],
             [
              0.4444444444444444,
              "#bd3786"
             ],
             [
              0.5555555555555556,
              "#d8576b"
             ],
             [
              0.6666666666666666,
              "#ed7953"
             ],
             [
              0.7777777777777778,
              "#fb9f3a"
             ],
             [
              0.8888888888888888,
              "#fdca26"
             ],
             [
              1,
              "#f0f921"
             ]
            ],
            "type": "surface"
           }
          ],
          "table": [
           {
            "cells": {
             "fill": {
              "color": "#EBF0F8"
             },
             "line": {
              "color": "white"
             }
            },
            "header": {
             "fill": {
              "color": "#C8D4E3"
             },
             "line": {
              "color": "white"
             }
            },
            "type": "table"
           }
          ]
         },
         "layout": {
          "annotationdefaults": {
           "arrowcolor": "#2a3f5f",
           "arrowhead": 0,
           "arrowwidth": 1
          },
          "autotypenumbers": "strict",
          "coloraxis": {
           "colorbar": {
            "outlinewidth": 0,
            "ticks": ""
           }
          },
          "colorscale": {
           "diverging": [
            [
             0,
             "#8e0152"
            ],
            [
             0.1,
             "#c51b7d"
            ],
            [
             0.2,
             "#de77ae"
            ],
            [
             0.3,
             "#f1b6da"
            ],
            [
             0.4,
             "#fde0ef"
            ],
            [
             0.5,
             "#f7f7f7"
            ],
            [
             0.6,
             "#e6f5d0"
            ],
            [
             0.7,
             "#b8e186"
            ],
            [
             0.8,
             "#7fbc41"
            ],
            [
             0.9,
             "#4d9221"
            ],
            [
             1,
             "#276419"
            ]
           ],
           "sequential": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ],
           "sequentialminus": [
            [
             0,
             "#0d0887"
            ],
            [
             0.1111111111111111,
             "#46039f"
            ],
            [
             0.2222222222222222,
             "#7201a8"
            ],
            [
             0.3333333333333333,
             "#9c179e"
            ],
            [
             0.4444444444444444,
             "#bd3786"
            ],
            [
             0.5555555555555556,
             "#d8576b"
            ],
            [
             0.6666666666666666,
             "#ed7953"
            ],
            [
             0.7777777777777778,
             "#fb9f3a"
            ],
            [
             0.8888888888888888,
             "#fdca26"
            ],
            [
             1,
             "#f0f921"
            ]
           ]
          },
          "colorway": [
           "#636efa",
           "#EF553B",
           "#00cc96",
           "#ab63fa",
           "#FFA15A",
           "#19d3f3",
           "#FF6692",
           "#B6E880",
           "#FF97FF",
           "#FECB52"
          ],
          "font": {
           "color": "#2a3f5f"
          },
          "geo": {
           "bgcolor": "white",
           "lakecolor": "white",
           "landcolor": "#E5ECF6",
           "showlakes": true,
           "showland": true,
           "subunitcolor": "white"
          },
          "hoverlabel": {
           "align": "left"
          },
          "hovermode": "closest",
          "mapbox": {
           "style": "light"
          },
          "paper_bgcolor": "white",
          "plot_bgcolor": "#E5ECF6",
          "polar": {
           "angularaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "radialaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "scene": {
           "xaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "yaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           },
           "zaxis": {
            "backgroundcolor": "#E5ECF6",
            "gridcolor": "white",
            "gridwidth": 2,
            "linecolor": "white",
            "showbackground": true,
            "ticks": "",
            "zerolinecolor": "white"
           }
          },
          "shapedefaults": {
           "line": {
            "color": "#2a3f5f"
           }
          },
          "ternary": {
           "aaxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "baxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           },
           "bgcolor": "#E5ECF6",
           "caxis": {
            "gridcolor": "white",
            "linecolor": "white",
            "ticks": ""
           }
          },
          "title": {
           "x": 0.05
          },
          "xaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          },
          "yaxis": {
           "automargin": true,
           "gridcolor": "white",
           "linecolor": "white",
           "ticks": "",
           "title": {
            "standoff": 15
           },
           "zerolinecolor": "white",
           "zerolinewidth": 2
          }
         }
        },
        "title": {
         "text": "aceleración con respecto a la distancia recorrida en el álabe"
        },
        "xaxis": {
         "autorange": true,
         "range": [
          0.02,
          0.09900000000000007
         ],
         "title": {
          "text": "R[m]"
         },
         "type": "linear"
        },
        "yaxis": {
         "autorange": true,
         "range": [
          -1.632324787268192e+56,
          3.101417095809565e+57
         ],
         "title": {
          "text": "[m/s^2]"
         },
         "type": "linear"
        }
       }
      },
      "image/png": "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",
      "text/html": [
       "<div>                            <div id=\"2841434a-a3a0-4fc9-aa16-c599409038da\" class=\"plotly-graph-div\" style=\"height:525px; width:100%;\"></div>            <script type=\"text/javascript\">                require([\"plotly\"], function(Plotly) {                    window.PLOTLYENV=window.PLOTLYENV || {};                                    if (document.getElementById(\"2841434a-a3a0-4fc9-aa16-c599409038da\")) {                    Plotly.newPlot(                        \"2841434a-a3a0-4fc9-aa16-c599409038da\",                        [{\"mode\": \"lines\", \"name\": \"acc radial\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [5.935726499157057e+56, 6.232512824114911e+56, 6.529299149072764e+56, 6.826085474030618e+56, 7.12287179898847e+56, 7.419658123946323e+56, 7.716444448904175e+56, 8.01323077386203e+56, 8.310017098819882e+56, 8.606803423777736e+56, 8.903589748735589e+56, 9.200376073693442e+56, 9.497162398651296e+56, 9.79394872360915e+56, 1.0090735048567003e+57, 1.0387521373524855e+57, 1.068430769848271e+57, 1.0981094023440562e+57, 1.1277880348398415e+57, 1.1574666673356269e+57, 1.1871452998314122e+57, 1.2168239323271976e+57, 1.2465025648229828e+57, 1.2761811973187681e+57, 1.3058598298145535e+57, 1.3355384623103386e+57, 1.3652170948061239e+57, 1.3948957273019093e+57, 1.4245743597976946e+57, 1.4542529922934798e+57, 1.4839316247892652e+57, 1.5136102572850505e+57, 1.5432888897808358e+57, 1.572967522276621e+57, 1.6026461547724066e+57, 1.632324787268192e+57, 1.662003419763977e+57, 1.6916820522597624e+57, 1.7213606847555476e+57, 1.7510393172513332e+57, 1.7807179497471185e+57, 1.8103965822429038e+57, 1.840075214738689e+57, 1.8697538472344743e+57, 1.8994324797302595e+57, 1.929111112226045e+57, 1.9587897447218304e+57, 1.9884683772176156e+57, 2.018147009713401e+57, 2.047825642209186e+57, 2.0775042747049718e+57, 2.107182907200757e+57, 2.1368615396965423e+57, 2.1665401721923275e+57, 2.1962188046881128e+57, 2.225897437183898e+57, 2.2555760696796836e+57, 2.285254702175469e+57, 2.314933334671254e+57, 2.3446119671670394e+57, 2.3742905996628247e+57, 2.4039692321586103e+57, 2.4336478646543955e+57, 2.4633264971501808e+57, 2.493005129645966e+57, 2.5226837621417513e+57, 2.5523623946375365e+57, 2.5820410271333218e+57, 2.611719659629107e+57, 2.6413982921248923e+57, 2.6710769246206776e+57, 2.700755557116463e+57, 2.7304341896122484e+57, 2.7601128221080337e+57, 2.789791454603819e+57, 2.8194700870996042e+57, 2.8491487195953895e+57, 2.8788273520911747e+57, 2.9085059845869603e+57, 2.9381846170827456e+57]}, {\"mode\": \"lines\", \"name\": \"acc corriolis\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [9.447002131823966e+54, 9.919352238415165e+54, 1.0391702345006364e+55, 1.0864052451597563e+55, 1.133640255818876e+55, 1.180875266477996e+55, 1.2281102771371159e+55, 1.2753452877962357e+55, 1.3225802984553556e+55, 1.3698153091144757e+55, 1.4170503197735953e+55, 1.464285330432715e+55, 1.5115203410918352e+55, 1.5587553517509554e+55, 1.605990362410075e+55, 1.6532253730691948e+55, 1.700460383728315e+55, 1.7476953943874345e+55, 1.7949304050465543e+55, 1.8421654157056745e+55, 1.8894004263647943e+55, 1.9366354370239142e+55, 1.983870447683034e+55, 2.031105458342154e+55, 2.0783404690012737e+55, 2.1255754796603936e+55, 2.1728104903195134e+55, 2.2200455009786335e+55, 2.267280511637753e+55, 2.314515522296873e+55, 2.361750532955993e+55, 2.4089855436151127e+55, 2.456220554274233e+55, 2.5034555649333524e+55, 2.5506905755924725e+55, 2.5979255862515926e+55, 2.645160596910712e+55, 2.692395607569832e+55, 2.739630618228952e+55, 2.786865628888072e+55, 2.8341006395471916e+55, 2.8813356502063117e+55, 2.9285706608654313e+55, 2.9758056715245514e+55, 3.023040682183671e+55, 3.070275692842791e+55, 3.117510703501911e+55, 3.164745714161031e+55, 3.2119807248201504e+55, 3.2592157354792705e+55, 3.3064507461383907e+55, 3.35368575679751e+55, 3.4009207674566304e+55, 3.44815577811575e+55, 3.4953907887748695e+55, 3.5426257994339896e+55, 3.58986081009311e+55, 3.6370958207522293e+55, 3.6843308314113495e+55, 3.731565842070469e+55, 3.778800852729589e+55, 3.8260358633887093e+55, 3.873270874047829e+55, 3.920505884706949e+55, 3.9677408953660686e+55, 4.014975906025188e+55, 4.0622109166843083e+55, 4.1094459273434284e+55, 4.156680938002548e+55, 4.203915948661668e+55, 4.2511509593207877e+55, 4.298385969979907e+55, 4.345620980639028e+55, 4.3928559912981475e+55, 4.4400910019572676e+55, 4.487326012616387e+55, 4.534561023275507e+55, 4.581796033934627e+55, 4.629031044593747e+55, 4.6762660552528666e+55]}, {\"mode\": \"lines\", \"name\": \"acc centr\\u00edpeta\", \"type\": \"scatter\", \"x\": [0.02, 0.021, 0.022000000000000002, 0.023000000000000003, 0.024000000000000004, 0.025000000000000005, 0.026000000000000006, 0.027000000000000007, 0.028000000000000008, 0.02900000000000001, 0.03000000000000001, 0.03100000000000001, 0.032000000000000015, 0.033000000000000015, 0.034000000000000016, 0.03500000000000002, 0.03600000000000002, 0.03700000000000002, 0.03800000000000002, 0.03900000000000002, 0.04000000000000002, 0.04100000000000002, 0.04200000000000002, 0.043000000000000024, 0.044000000000000025, 0.045000000000000026, 0.04600000000000003, 0.04700000000000003, 0.04800000000000003, 0.04900000000000003, 0.05000000000000003, 0.05100000000000003, 0.05200000000000003, 0.05300000000000003, 0.054000000000000034, 0.055000000000000035, 0.056000000000000036, 0.05700000000000004, 0.05800000000000004, 0.05900000000000004, 0.06000000000000004, 0.06100000000000004, 0.06200000000000004, 0.06300000000000004, 0.06400000000000004, 0.06500000000000004, 0.06600000000000004, 0.06700000000000005, 0.06800000000000005, 0.06900000000000005, 0.07000000000000005, 0.07100000000000005, 0.07200000000000005, 0.07300000000000005, 0.07400000000000005, 0.07500000000000005, 0.07600000000000005, 0.07700000000000005, 0.07800000000000006, 0.07900000000000006, 0.08000000000000006, 0.08100000000000006, 0.08200000000000006, 0.08300000000000006, 0.08400000000000006, 0.08500000000000006, 0.08600000000000006, 0.08700000000000006, 0.08800000000000006, 0.08900000000000007, 0.09000000000000007, 0.09100000000000007, 0.09200000000000007, 0.09300000000000007, 0.09400000000000007, 0.09500000000000007, 0.09600000000000007, 0.09700000000000007, 0.09800000000000007, 0.09900000000000007], \"y\": [315.82734083485946, 331.61870787660246, 347.41007491834546, 363.2014419600884, 378.9928090018314, 394.7841760435744, 410.5755430853174, 426.36691012706035, 442.15827716880335, 457.94964421054635, 473.74101125228935, 489.5323782940323, 505.32374533577536, 521.1151123775184, 536.9064794192614, 552.6978464610044, 568.4892135027474, 584.2805805444902, 600.0719475862333, 615.8633146279763, 631.6546816697193, 647.4460487114623, 663.2374157532053, 679.0287827949483, 694.8201498366913, 710.6115168784341, 726.4028839201771, 742.1942509619201, 757.9856180036631, 773.7769850454061, 789.5683520871492, 805.3597191288922, 821.1510861706352, 836.942453212378, 852.733820254121, 868.525187295864, 884.316554337607, 900.10792137935, 915.899288421093, 931.690655462836, 947.482022504579, 963.2733895463219, 979.0647565880649, 994.8561236298079, 1010.6474906715509, 1026.4388577132938, 1042.230224755037, 1058.0215917967798, 1073.812958838523, 1089.6043258802658, 1105.395692922009, 1121.1870599637518, 1136.978427005495, 1152.7697940472378, 1168.5611610889807, 1184.3525281307238, 1200.1438951724667, 1215.9352622142098, 1231.7266292559527, 1247.5179962976958, 1263.3093633394387, 1279.1007303811816, 1294.8920974229247, 1310.6834644646676, 1326.4748315064107, 1342.2661985481536, 1358.0575655898967, 1373.8489326316396, 1389.6402996733827, 1405.4316667151256, 1421.2230337568685, 1437.0144007986116, 1452.8057678403545, 1468.5971348820976, 1484.3885019238405, 1500.1798689655836, 1515.9712360073265, 1531.7626030490694, 1547.5539700908125, 1563.3453371325554]}],                        {\"template\": {\"data\": {\"bar\": [{\"error_x\": {\"color\": \"#2a3f5f\"}, \"error_y\": {\"color\": \"#2a3f5f\"}, \"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"bar\"}], \"barpolar\": [{\"marker\": {\"line\": {\"color\": \"#E5ECF6\", \"width\": 0.5}}, \"type\": \"barpolar\"}], \"carpet\": [{\"aaxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"baxis\": {\"endlinecolor\": \"#2a3f5f\", \"gridcolor\": \"white\", \"linecolor\": \"white\", \"minorgridcolor\": \"white\", \"startlinecolor\": \"#2a3f5f\"}, \"type\": \"carpet\"}], \"choropleth\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"choropleth\"}], \"contour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"contour\"}], \"contourcarpet\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"contourcarpet\"}], \"heatmap\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmap\"}], \"heatmapgl\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"heatmapgl\"}], \"histogram\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"histogram\"}], \"histogram2d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2d\"}], \"histogram2dcontour\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"histogram2dcontour\"}], \"mesh3d\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"type\": \"mesh3d\"}], \"parcoords\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"parcoords\"}], \"pie\": [{\"automargin\": true, \"type\": \"pie\"}], \"scatter\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter\"}], \"scatter3d\": [{\"line\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatter3d\"}], \"scattercarpet\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattercarpet\"}], \"scattergeo\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergeo\"}], \"scattergl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattergl\"}], \"scattermapbox\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scattermapbox\"}], \"scatterpolar\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolar\"}], \"scatterpolargl\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterpolargl\"}], \"scatterternary\": [{\"marker\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"type\": \"scatterternary\"}], \"surface\": [{\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}, \"colorscale\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"type\": \"surface\"}], \"table\": [{\"cells\": {\"fill\": {\"color\": \"#EBF0F8\"}, \"line\": {\"color\": \"white\"}}, \"header\": {\"fill\": {\"color\": \"#C8D4E3\"}, \"line\": {\"color\": \"white\"}}, \"type\": \"table\"}]}, \"layout\": {\"annotationdefaults\": {\"arrowcolor\": \"#2a3f5f\", \"arrowhead\": 0, \"arrowwidth\": 1}, \"autotypenumbers\": \"strict\", \"coloraxis\": {\"colorbar\": {\"outlinewidth\": 0, \"ticks\": \"\"}}, \"colorscale\": {\"diverging\": [[0, \"#8e0152\"], [0.1, \"#c51b7d\"], [0.2, \"#de77ae\"], [0.3, \"#f1b6da\"], [0.4, \"#fde0ef\"], [0.5, \"#f7f7f7\"], [0.6, \"#e6f5d0\"], [0.7, \"#b8e186\"], [0.8, \"#7fbc41\"], [0.9, \"#4d9221\"], [1, \"#276419\"]], \"sequential\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]], \"sequentialminus\": [[0.0, \"#0d0887\"], [0.1111111111111111, \"#46039f\"], [0.2222222222222222, \"#7201a8\"], [0.3333333333333333, \"#9c179e\"], [0.4444444444444444, \"#bd3786\"], [0.5555555555555556, \"#d8576b\"], [0.6666666666666666, \"#ed7953\"], [0.7777777777777778, \"#fb9f3a\"], [0.8888888888888888, \"#fdca26\"], [1.0, \"#f0f921\"]]}, \"colorway\": [\"#636efa\", \"#EF553B\", \"#00cc96\", \"#ab63fa\", \"#FFA15A\", \"#19d3f3\", \"#FF6692\", \"#B6E880\", \"#FF97FF\", \"#FECB52\"], \"font\": {\"color\": \"#2a3f5f\"}, \"geo\": {\"bgcolor\": \"white\", \"lakecolor\": \"white\", \"landcolor\": \"#E5ECF6\", \"showlakes\": true, \"showland\": true, \"subunitcolor\": \"white\"}, \"hoverlabel\": {\"align\": \"left\"}, \"hovermode\": \"closest\", \"mapbox\": {\"style\": \"light\"}, \"paper_bgcolor\": \"white\", \"plot_bgcolor\": \"#E5ECF6\", \"polar\": {\"angularaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"radialaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"scene\": {\"xaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"yaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}, \"zaxis\": {\"backgroundcolor\": \"#E5ECF6\", \"gridcolor\": \"white\", \"gridwidth\": 2, \"linecolor\": \"white\", \"showbackground\": true, \"ticks\": \"\", \"zerolinecolor\": \"white\"}}, \"shapedefaults\": {\"line\": {\"color\": \"#2a3f5f\"}}, \"ternary\": {\"aaxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"baxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}, \"bgcolor\": \"#E5ECF6\", \"caxis\": {\"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\"}}, \"title\": {\"x\": 0.05}, \"xaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}, \"yaxis\": {\"automargin\": true, \"gridcolor\": \"white\", \"linecolor\": \"white\", \"ticks\": \"\", \"title\": {\"standoff\": 15}, \"zerolinecolor\": \"white\", \"zerolinewidth\": 2}}}, \"title\": {\"text\": \"aceleraci\\u00f3n con respecto a la distancia recorrida en el \\u00e1labe\"}, \"xaxis\": {\"title\": {\"text\": \"R[m]\"}}, \"yaxis\": {\"title\": {\"text\": \"[m/s^2]\"}}},                        {\"responsive\": true}                    ).then(function(){\n",
       "                            \n",
       "var gd = document.getElementById('2841434a-a3a0-4fc9-aa16-c599409038da');\n",
       "var x = new MutationObserver(function (mutations, observer) {{\n",
       "        var display = window.getComputedStyle(gd).display;\n",
       "        if (!display || display === 'none') {{\n",
       "            console.log([gd, 'removed!']);\n",
       "            Plotly.purge(gd);\n",
       "            observer.disconnect();\n",
       "        }}\n",
       "}});\n",
       "\n",
       "// Listen for the removal of the full notebook cells\n",
       "var notebookContainer = gd.closest('#notebook-container');\n",
       "if (notebookContainer) {{\n",
       "    x.observe(notebookContainer, {childList: true});\n",
       "}}\n",
       "\n",
       "// Listen for the clearing of the current output cell\n",
       "var outputEl = gd.closest('.output');\n",
       "if (outputEl) {{\n",
       "    x.observe(outputEl, {childList: true});\n",
       "}}\n",
       "\n",
       "                        })                };                });            </script>        </div>"
      ]
     },
     "metadata": {},
     "output_type": "display_data"
    }
   ],
   "source": [
    "#datos\n",
    "r0=2/100 #[m]\n",
    "rf=10/100 #[m]\n",
    "d=rf-r0 #[m] distancia alabe\n",
    "O=1200*(2*np.pi/60)#[rad/s]\n",
    "\n",
    "#análisis\n",
    "R=np.arange(r0,rf,0.001) #lista numérica - radio\n",
    "vr=R*np.sinh(O) #velocidad radial [m/s]\n",
    "vt=R*O\n",
    "vv=np.sqrt(vr**2+vt**2)\n",
    "ar=vr*O**2 #ac radial\n",
    "acr=2*vr*O\n",
    "act=R*(O**2)\n",
    "\n",
    "#plot velocidades\n",
    "fig=go.Figure()\n",
    "\n",
    "fig.add_trace(go.Scatter(x=R, y=vr, \n",
    "                         mode='lines', \n",
    "                         name='vel radial'))\n",
    "fig.add_trace(go.Scatter(x=R, y=vt, \n",
    "                         mode='lines', \n",
    "                         name='vel tang'))\n",
    "fig.add_trace(go.Scatter(x=R, y=vv, \n",
    "                         mode='lines', \n",
    "                         name='vel total'))\n",
    "\n",
    "fig.update_layout(title='velocidad con respecto a la distancia recorrida en el álabe',\n",
    "                   xaxis_title='R[m]',\n",
    "                   yaxis_title='[m/s^2]')\n",
    "fig.show()\n",
    "#plot aceleraciones\n",
    "fig=go.Figure()\n",
    "\n",
    "fig.add_trace(go.Scatter(x=R, y=ar, \n",
    "                         mode='lines', \n",
    "                         name='acc radial'))\n",
    "fig.add_trace(go.Scatter(x=R, y=acr, \n",
    "                         mode='lines', \n",
    "                         name='acc corriolis'))\n",
    "fig.add_trace(go.Scatter(x=R, y=act, \n",
    "                         mode='lines', \n",
    "                         name='acc centrípeta'))\n",
    "\n",
    "fig.update_layout(title='aceleración con respecto a la distancia recorrida en el álabe',\n",
    "                   xaxis_title='R[m]',\n",
    "                   yaxis_title='[m/s^2]')\n",
    "fig.show()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.8.8"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 4
}







