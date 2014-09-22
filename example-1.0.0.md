<pre>{
  "nexml": {
    "@generator": "Phylografter nexml-json exporter", 
    "@id": "study", 
    "@nexml2json": "1.0.0", 
    "@nexmljson": "http://purl.org/opentree/nexson", 
    "@version": "0.9", 
    "@xmlns": {
      "$": "http://www.nexml.org/2009", 
      "nex": "http://www.nexml.org/2009", 
      "ot": "http://purl.org/opentree-terms#", 
      "xsd": "http://www.w3.org/2001/XMLSchema#", 
      "xsi": "http://www.w3.org/2001/XMLSchema-instance"
    }, 
    "^bogus_timestamp": "2014-09-12T20:23:43.188540", 
    "^ot:agents": {
      "agent": [
        {
          "@description": "validator of NexSON constraints as well as constraints that would allow a study to be imported into the Open Tree of Life's phylogenetic synthesis tools", 
          "@id": "peyotl-validator", 
          "@name": "validate_ot_nexson.py", 
          "@url": "https://github.com/OpenTreeOfLife/peyotl", 
          "@version": "0.0.4a", 
          "invocation": {
            "commandLine": [
              "--embed", 
              "--agent-only"
            ], 
            "otherProperty": [
              {
                "name": "pythonVersion", 
                "value": "2.7.5+"
              }, 
              {
                "name": "pythonImplementation", 
                "value": "CPython"
              }
            ]
          }
        }
      ]
    }, 
    "^ot:annotationEvents": {
      "annotation": [
        {
          "@description": "Open Tree NexSON validation", 
          "@id": "peyotl-validator-event", 
          "@passedChecks": true, 
          "@preserve": false, 
          "@wasAssociatedWithAgentId": "peyotl-validator", 
          "message": [
            {
              "@code": "UNRECOGNIZED_KEY", 
              "@severity": "WARNING", 
              "data": [
                "^bogus_timestamp", 
                "^ot:testCount"
              ], 
              "refersTo": {
                "@idref": "study", 
                "@top": "nexml"
              }
            }, 
            {
              "@code": "MISSING_OPTIONAL_KEY", 
              "@severity": "WARNING", 
              "data": [
                "^ot:dataDeposit"
              ], 
              "refersTo": {
                "@idref": "study", 
                "@top": "nexml"
              }
            }
          ]
        }
      ]
    }, 
    "^ot:candidateTreeForSynthesis": [], 
    "^ot:curatorName": "Rick Ree", 
    "^ot:focalClade": 99252, 
    "^ot:focalCladeOTTTaxonName": "Magnoliophyta", 
    "^ot:messages": {
      "message": []
    }, 
    "^ot:studyId": "10", 
    "^ot:studyPublication": {
      "@href": "http://dx.doi.org/10.1073/pnas.0709121104"
    }, 
    "^ot:studyPublicationReference": "Jansen, Robert K., Zhengqiu Cai, Linda A. Raubeson, Henry Daniell, Claude W. dePamphilis, James Leebens-Mack, Kai F. M\u00fcller, et al. 2007. Analysis of 81 genes from 64 plastid genomes resolves relationships in angiosperms and identifies genome-scale evolutionary patterns. Proceedings of the National Academy of Sciences 104, no. 49 (December 4): 19369 -19374. doi:10.1073/pnas.0709121104.", 
    "^ot:studyYear": 2007, 
    "^ot:tag": [], 
    "^ot:testCount": 3, 
    "otus": [
      {
        "@id": "otus10", 
        "otu": [
          {
            "@id": "otu128", 
            "^ot:originalLabel": "Cycas", 
            "^ot:ottId": 99238, 
            "^ot:ottTaxonName": "Cycas"
          }, 
          {
            "@id": "otu129", 
            "^ot:originalLabel": "Ginkgo", 
            "^ot:ottId": 950165, 
            "^ot:ottTaxonName": "Ginkgo"
          }, 
          {
            "@id": "otu130", 
            "^ot:originalLabel": "Pinus", 
            "^ot:ottId": 771683, 
            "^ot:ottTaxonName": "Pinus"
          }, 
          {
            "@id": "otu131", 
            "^ot:originalLabel": "Amborella", 
            "^ot:ottId": 303952, 
            "^ot:ottTaxonName": "Amborella"
          }, 
          {
            "@id": "otu132", 
            "^ot:originalLabel": "Nuphar", 
            "^ot:ottId": 583532, 
            "^ot:ottTaxonName": "Nuphar"
          }, 
          {
            "@id": "otu133", 
            "^ot:originalLabel": "Nymphaea", 
            "^ot:ottId": 583523, 
            "^ot:ottTaxonName": "Nymphaea"
          }, 
          {
            "@id": "otu134", 
            "^ot:originalLabel": "Illicium", 
            "^ot:ottId": 35784, 
            "^ot:ottTaxonName": "Illicium"
          }, 
          {
            "@id": "otu135", 
            "^ot:originalLabel": "Chloranthus", 
            "^ot:ottId": 815629, 
            "^ot:ottTaxonName": "Chloranthus"
          }, 
          {
            "@id": "otu136", 
            "^ot:originalLabel": "Calycanthus", 
            "^ot:ottId": 930002, 
            "^ot:ottTaxonName": "Calycanthus"
          }, 
          {
            "@id": "otu137", 
            "^ot:originalLabel": "Liriodendron", 
            "^ot:ottId": 863069, 
            "^ot:ottTaxonName": "Liriodendron"
          }, 
          {
            "@id": "otu138", 
            "^ot:originalLabel": "Drimys", 
            "^ot:ottId": 777323, 
            "^ot:ottTaxonName": "Drimys"
          }, 
          {
            "@id": "otu139", 
            "^ot:originalLabel": "Piper", 
            "^ot:ottId": 283089, 
            "^ot:ottTaxonName": "Piper"
          }, 
          {
            "@id": "otu140", 
            "^ot:originalLabel": "Nandina", 
            "^ot:ottId": 681927, 
            "^ot:ottTaxonName": "Nandina"
          }, 
          {
            "@id": "otu141", 
            "^ot:originalLabel": "Ranunculus", 
            "^ot:ottId": 387812, 
            "^ot:ottTaxonName": "Ranunculus"
          }, 
          {
            "@id": "otu142", 
            "^ot:originalLabel": "Platanus", 
            "^ot:ottId": 62539, 
            "^ot:ottTaxonName": "Platanus"
          }, 
          {
            "@id": "otu143", 
            "^ot:originalLabel": "Buxus", 
            "^ot:ottId": 1000250, 
            "^ot:ottTaxonName": "Buxus"
          }, 
          {
            "@id": "otu144", 
            "^ot:originalLabel": "Vitis", 
            "^ot:ottId": 329893, 
            "^ot:ottTaxonName": "Vitis"
          }, 
          {
            "@id": "otu145", 
            "^ot:originalLabel": "Pelargonium", 
            "^ot:ottId": 372825, 
            "^ot:ottTaxonName": "Pelargonium"
          }, 
          {
            "@id": "otu146", 
            "^ot:originalLabel": "Eucalyptus", 
            "^ot:ottId": 1015498, 
            "^ot:ottTaxonName": "Eucalyptus"
          }, 
          {
            "@id": "otu147", 
            "^ot:originalLabel": "Oenothera", 
            "^ot:ottId": 1015472, 
            "^ot:ottTaxonName": "Oenothera"
          }, 
          {
            "@id": "otu148", 
            "^ot:originalLabel": "Citrus", 
            "^ot:ottId": 929678, 
            "^ot:ottTaxonName": "Citrus"
          }, 
          {
            "@id": "otu149", 
            "^ot:originalLabel": "Gossypium", 
            "^ot:ottId": 800239, 
            "^ot:ottTaxonName": "Gossypium"
          }, 
          {
            "@id": "otu150", 
            "^ot:originalLabel": "Arabidopsis", 
            "^ot:ottId": 309275, 
            "^ot:ottTaxonName": "Arabidopsis"
          }, 
          {
            "@id": "otu151", 
            "^ot:originalLabel": "Brassica", 
            "^ot:ottId": 309288, 
            "^ot:ottTaxonName": "Brassica"
          }, 
          {
            "@id": "otu152", 
            "^ot:originalLabel": "Manihot", 
            "^ot:ottId": 339367, 
            "^ot:ottTaxonName": "Manihot"
          }, 
          {
            "@id": "otu153", 
            "^ot:originalLabel": "Passiflora", 
            "^ot:ottId": 530199, 
            "^ot:ottTaxonName": "Passiflora"
          }, 
          {
            "@id": "otu154", 
            "^ot:originalLabel": "Populus", 
            "^ot:ottId": 530178, 
            "^ot:ottTaxonName": "Populus"
          }, 
          {
            "@id": "otu155", 
            "^ot:originalLabel": "Cucumis", 
            "^ot:ottId": 1006254, 
            "^ot:ottTaxonName": "Cucumis"
          }, 
          {
            "@id": "otu156", 
            "^ot:originalLabel": "Morus", 
            "^ot:ottId": 658501, 
            "^ot:ottTaxonName": "Morus"
          }, 
          {
            "@id": "otu157", 
            "^ot:originalLabel": "Glycine", 
            "^ot:ottId": 459704, 
            "^ot:ottTaxonName": "Glycine"
          }, 
          {
            "@id": "otu158", 
            "^ot:originalLabel": "Lotus", 
            "^ot:ottId": 879017, 
            "^ot:ottTaxonName": "Lotus"
          }, 
          {
            "@id": "otu159", 
            "^ot:originalLabel": "Medicago", 
            "^ot:ottId": 1086823, 
            "^ot:ottTaxonName": "Medicago"
          }, 
          {
            "@id": "otu160", 
            "^ot:originalLabel": "Spinacia", 
            "^ot:ottId": 317799, 
            "^ot:ottTaxonName": "Spinacia"
          }, 
          {
            "@id": "otu161", 
            "^ot:originalLabel": "Panax", 
            "^ot:ottId": 524072, 
            "^ot:ottTaxonName": "Panax"
          }, 
          {
            "@id": "otu162", 
            "^ot:originalLabel": "Anethum", 
            "^ot:ottId": 77698, 
            "^ot:ottTaxonName": "Anethum"
          }, 
          {
            "@id": "otu163", 
            "^ot:originalLabel": "Daucus", 
            "^ot:ottId": 372841, 
            "^ot:ottTaxonName": "Daucus"
          }, 
          {
            "@id": "otu164", 
            "^ot:originalLabel": "Trachelium", 
            "^ot:ottId": 177499, 
            "^ot:ottTaxonName": "Trachelium"
          }, 
          {
            "@id": "otu165", 
            "^ot:originalLabel": "Scaevola", 
            "^ot:ottId": 126701, 
            "^ot:ottTaxonName": "Scaevola"
          }, 
          {
            "@id": "otu166", 
            "^ot:originalLabel": "Helianthus", 
            "^ot:ottId": 515718, 
            "^ot:ottTaxonName": "Helianthus"
          }, 
          {
            "@id": "otu167", 
            "^ot:originalLabel": "Lactuca", 
            "^ot:ottId": 515705, 
            "^ot:ottTaxonName": "Lactuca"
          }, 
          {
            "@id": "otu168", 
            "^ot:originalLabel": "Coffea", 
            "^ot:ottId": 1001054, 
            "^ot:ottTaxonName": "Coffea"
          }, 
          {
            "@id": "otu169", 
            "^ot:originalLabel": "Jasminum", 
            "^ot:ottId": 23725, 
            "^ot:ottTaxonName": "Jasminum"
          }, 
          {
            "@id": "otu170", 
            "^ot:originalLabel": "Ipomoea", 
            "^ot:ottId": 494853, 
            "^ot:ottTaxonName": "Ipomoea"
          }, 
          {
            "@id": "otu171", 
            "^ot:originalLabel": "Nictom", 
            "^ot:ottId": 967556, 
            "^ot:ottTaxonName": "Nicotiana tomentosa"
          }, 
          {
            "@id": "otu172", 
            "^ot:originalLabel": "Nicsyl", 
            "^ot:ottId": 222794, 
            "^ot:ottTaxonName": "Nicotiana sylvestris"
          }, 
          {
            "@id": "otu173", 
            "^ot:originalLabel": "Nictab", 
            "^ot:ottId": 222787, 
            "^ot:ottTaxonName": "Nicotiana tabacum"
          }, 
          {
            "@id": "otu174", 
            "^ot:originalLabel": "Atropa", 
            "^ot:ottId": 543092, 
            "^ot:ottTaxonName": "Atropa"
          }, 
          {
            "@id": "otu175", 
            "^ot:originalLabel": "Sollyc", 
            "^ot:ottId": 378964, 
            "^ot:ottTaxonName": "Solanum lycopersicum"
          }, 
          {
            "@id": "otu176", 
            "^ot:originalLabel": "Solbul", 
            "^ot:ottId": 475230, 
            "^ot:ottTaxonName": "Solanum bulbocastanum"
          }, 
          {
            "@id": "otu177", 
            "^ot:originalLabel": "Soltub", 
            "^ot:ottId": 494835, 
            "^ot:ottTaxonName": "Solanum tuberosum"
          }, 
          {
            "@id": "otu178", 
            "^ot:originalLabel": "Acoamer", 
            "^ot:ottId": 889466, 
            "^ot:ottTaxonName": "Acorus americanus"
          }, 
          {
            "@id": "otu179", 
            "^ot:originalLabel": "Acocal", 
            "^ot:ottId": 1008193, 
            "^ot:ottTaxonName": "Acorus calamus"
          }, 
          {
            "@id": "otu180", 
            "^ot:originalLabel": "Dioscorea", 
            "^ot:ottId": 781622, 
            "^ot:ottTaxonName": "Dioscorea"
          }, 
          {
            "@id": "otu181", 
            "^ot:originalLabel": "Phalaenopsis", 
            "^ot:ottId": 995670, 
            "^ot:ottTaxonName": "Phalaenopsis"
          }, 
          {
            "@id": "otu182", 
            "^ot:originalLabel": "Yucca", 
            "^ot:ottId": 548110, 
            "^ot:ottTaxonName": "Yucca"
          }, 
          {
            "@id": "otu183", 
            "^ot:originalLabel": "Elaeis", 
            "^ot:ottId": 891126, 
            "^ot:ottTaxonName": "Elaeis"
          }, 
          {
            "@id": "otu184", 
            "^ot:originalLabel": "Musa", 
            "^ot:ottId": 207473, 
            "^ot:ottTaxonName": "Musa"
          }, 
          {
            "@id": "otu185", 
            "^ot:originalLabel": "Typha", 
            "^ot:ottId": 613197, 
            "^ot:ottTaxonName": "Typha"
          }, 
          {
            "@id": "otu186", 
            "^ot:originalLabel": "Zea", 
            "^ot:ottId": 605186, 
            "^ot:ottTaxonName": "Zea"
          }, 
          {
            "@id": "otu187", 
            "^ot:originalLabel": "Saccharum", 
            "^ot:ottId": 1079469, 
            "^ot:ottTaxonName": "Saccharum"
          }, 
          {
            "@id": "otu188", 
            "^ot:originalLabel": "Sorghum", 
            "^ot:ottId": 553001, 
            "^ot:ottTaxonName": "Sorghum"
          }, 
          {
            "@id": "otu189", 
            "^ot:originalLabel": "Oryza", 
            "^ot:ottId": 135764, 
            "^ot:ottTaxonName": "Oryza"
          }, 
          {
            "@id": "otu190", 
            "^ot:originalLabel": "Hordeum", 
            "^ot:ottId": 649371, 
            "^ot:ottTaxonName": "Hordeum"
          }, 
          {
            "@id": "otu191", 
            "^ot:originalLabel": "Triticum", 
            "^ot:ottId": 31937, 
            "^ot:ottTaxonName": "Triticum"
          }
        ]
      }
    ], 
    "trees": [
      {
        "@id": "trees10", 
        "@otus": "otus10", 
        "tree": [
          {
            "@id": "tree3", 
            "@xsi:type": "nex:FloatTree", 
            "^ot:branchLengthDescription": "", 
            "^ot:branchLengthMode": "ot:substitutionCount", 
            "^ot:branchLengthTimeUnit": "", 
            "^ot:curatedType": "ML bootstrap consensus", 
            "^ot:inGroupClade": "node510", 
            "^ot:outGroupEdge": "", 
            "^ot:specifiedRoot": "", 
            "^ot:tag": [], 
            "edge": [
              {
                "@id": "edge506", 
                "@length": 0.0657474, 
                "@source": "node505", 
                "@target": "node506"
              }, 
              {
                "@id": "edge507", 
                "@length": 0.0647205, 
                "@source": "node505", 
                "@target": "node507"
              }, 
              {
                "@id": "edge508", 
                "@length": 0.0206847, 
                "@source": "node505", 
                "@target": "node508"
              }, 
              {
                "@id": "edge509", 
                "@length": 0.14214, 
                "@source": "node508", 
                "@target": "node509"
              }, 
              {
                "@id": "edge510", 
                "@length": 0.205147, 
                "@source": "node508", 
                "@target": "node510"
              }, 
              {
                "@id": "edge511", 
                "@length": 0.0485924, 
                "@source": "node510", 
                "@target": "node511"
              }, 
              {
                "@id": "edge512", 
                "@length": 0.00643653, 
                "@source": "node510", 
                "@target": "node512"
              }, 
              {
                "@id": "edge513", 
                "@length": 0.0465494, 
                "@source": "node512", 
                "@target": "node513"
              }, 
              {
                "@id": "edge514", 
                "@length": 0.00872212, 
                "@source": "node513", 
                "@target": "node514"
              }, 
              {
                "@id": "edge515", 
                "@length": 0.0142822, 
                "@source": "node513", 
                "@target": "node515"
              }, 
              {
                "@id": "edge516", 
                "@length": 0.0088777, 
                "@source": "node512", 
                "@target": "node516"
              }, 
              {
                "@id": "edge517", 
                "@length": 0.0411084, 
                "@source": "node516", 
                "@target": "node517"
              }, 
              {
                "@id": "edge518", 
                "@length": 0.0119553, 
                "@source": "node516", 
                "@target": "node518"
              }, 
              {
                "@id": "edge519", 
                "@length": 0.000876523, 
                "@source": "node518", 
                "@target": "node519"
              }, 
              {
                "@id": "edge520", 
                "@length": 0.032912, 
                "@source": "node519", 
                "@target": "node520"
              }, 
              {
                "@id": "edge521", 
                "@length": 0.00387395, 
                "@source": "node519", 
                "@target": "node521"
              }, 
              {
                "@id": "edge522", 
                "@length": 0.00272434, 
                "@source": "node521", 
                "@target": "node522"
              }, 
              {
                "@id": "edge523", 
                "@length": 0.0343181, 
                "@source": "node522", 
                "@target": "node523"
              }, 
              {
                "@id": "edge524", 
                "@length": 0.015671, 
                "@source": "node522", 
                "@target": "node524"
              }, 
              {
                "@id": "edge525", 
                "@length": 0.00378606, 
                "@source": "node521", 
                "@target": "node525"
              }, 
              {
                "@id": "edge526", 
                "@length": 0.0262401, 
                "@source": "node525", 
                "@target": "node526"
              }, 
              {
                "@id": "edge527", 
                "@length": 0.0916455, 
                "@source": "node525", 
                "@target": "node527"
              }, 
              {
                "@id": "edge528", 
                "@length": 0.00115635, 
                "@source": "node518", 
                "@target": "node528"
              }, 
              {
                "@id": "edge529", 
                "@length": 0.0178253, 
                "@source": "node528", 
                "@target": "node529"
              }, 
              {
                "@id": "edge530", 
                "@length": 0.0161044, 
                "@source": "node529", 
                "@target": "node530"
              }, 
              {
                "@id": "edge531", 
                "@length": 0.0368063, 
                "@source": "node530", 
                "@target": "node531"
              }, 
              {
                "@id": "edge532", 
                "@length": 0.0642401, 
                "@source": "node530", 
                "@target": "node532"
              }, 
              {
                "@id": "edge533", 
                "@length": 0.00282691, 
                "@source": "node529", 
                "@target": "node533"
              }, 
              {
                "@id": "edge534", 
                "@length": 0.0306161, 
                "@source": "node533", 
                "@target": "node534"
              }, 
              {
                "@id": "edge535", 
                "@length": 0.00475905, 
                "@source": "node533", 
                "@target": "node535"
              }, 
              {
                "@id": "edge536", 
                "@length": 0.0293763, 
                "@source": "node535", 
                "@target": "node536"
              }, 
              {
                "@id": "edge537", 
                "@length": 0.0196416, 
                "@source": "node535", 
                "@target": "node537"
              }, 
              {
                "@id": "edge538", 
                "@length": 0.00199661, 
                "@source": "node537", 
                "@target": "node538"
              }, 
              {
                "@id": "edge539", 
                "@length": 0.0307501, 
                "@source": "node538", 
                "@target": "node539"
              }, 
              {
                "@id": "edge540", 
                "@length": 0.00835193, 
                "@source": "node538", 
                "@target": "node540"
              }, 
              {
                "@id": "edge541", 
                "@length": 0.0021321, 
                "@source": "node540", 
                "@target": "node541"
              }, 
              {
                "@id": "edge542", 
                "@length": 0.00140932, 
                "@source": "node541", 
                "@target": "node542"
              }, 
              {
                "@id": "edge543", 
                "@length": 0.159258, 
                "@source": "node542", 
                "@target": "node543"
              }, 
              {
                "@id": "edge544", 
                "@length": 0.017864, 
                "@source": "node542", 
                "@target": "node544"
              }, 
              {
                "@id": "edge545", 
                "@length": 0.0249315, 
                "@source": "node544", 
                "@target": "node545"
              }, 
              {
                "@id": "edge546", 
                "@length": 0.0771931, 
                "@source": "node544", 
                "@target": "node546"
              }, 
              {
                "@id": "edge547", 
                "@length": 0.00677132, 
                "@source": "node541", 
                "@target": "node547"
              }, 
              {
                "@id": "edge548", 
                "@length": 0.0617219, 
                "@source": "node547", 
                "@target": "node548"
              }, 
              {
                "@id": "edge549", 
                "@length": 0.0067508, 
                "@source": "node547", 
                "@target": "node549"
              }, 
              {
                "@id": "edge550", 
                "@length": 0.0419048, 
                "@source": "node549", 
                "@target": "node550"
              }, 
              {
                "@id": "edge551", 
                "@length": 0.0707685, 
                "@source": "node549", 
                "@target": "node551"
              }, 
              {
                "@id": "edge552", 
                "@length": 0.0153794, 
                "@source": "node551", 
                "@target": "node552"
              }, 
              {
                "@id": "edge553", 
                "@length": 0.0162228, 
                "@source": "node551", 
                "@target": "node553"
              }, 
              {
                "@id": "edge554", 
                "@length": 0.00338555, 
                "@source": "node540", 
                "@target": "node554"
              }, 
              {
                "@id": "edge555", 
                "@length": 0.0426453, 
                "@source": "node554", 
                "@target": "node555"
              }, 
              {
                "@id": "edge556", 
                "@length": 0.0438017, 
                "@source": "node555", 
                "@target": "node556"
              }, 
              {
                "@id": "edge557", 
                "@length": 0.0244697, 
                "@source": "node555", 
                "@target": "node557"
              }, 
              {
                "@id": "edge558", 
                "@length": 0.0965723, 
                "@source": "node557", 
                "@target": "node558"
              }, 
              {
                "@id": "edge559", 
                "@length": 0.101561, 
                "@source": "node557", 
                "@target": "node559"
              }, 
              {
                "@id": "edge560", 
                "@length": 0.00576215, 
                "@source": "node554", 
                "@target": "node560"
              }, 
              {
                "@id": "edge561", 
                "@length": 0.0625564, 
                "@source": "node560", 
                "@target": "node561"
              }, 
              {
                "@id": "edge562", 
                "@length": 0.00355391, 
                "@source": "node560", 
                "@target": "node562"
              }, 
              {
                "@id": "edge563", 
                "@length": 0.0596976, 
                "@source": "node562", 
                "@target": "node563"
              }, 
              {
                "@id": "edge564", 
                "@length": 0.0438239, 
                "@source": "node562", 
                "@target": "node564"
              }, 
              {
                "@id": "edge565", 
                "@length": 0.058871, 
                "@source": "node564", 
                "@target": "node565"
              }, 
              {
                "@id": "edge566", 
                "@length": 0.00953982, 
                "@source": "node564", 
                "@target": "node566"
              }, 
              {
                "@id": "edge567", 
                "@length": 0.0507451, 
                "@source": "node566", 
                "@target": "node567"
              }, 
              {
                "@id": "edge568", 
                "@length": 0.075356, 
                "@source": "node566", 
                "@target": "node568"
              }, 
              {
                "@id": "edge569", 
                "@length": 0.00488245, 
                "@source": "node537", 
                "@target": "node569"
              }, 
              {
                "@id": "edge570", 
                "@length": 0.0858693, 
                "@source": "node569", 
                "@target": "node570"
              }, 
              {
                "@id": "edge571", 
                "@length": 0.0151607, 
                "@source": "node569", 
                "@target": "node571"
              }, 
              {
                "@id": "edge572", 
                "@length": 0.00669444, 
                "@source": "node571", 
                "@target": "node572"
              }, 
              {
                "@id": "edge573", 
                "@length": 0.0136815, 
                "@source": "node572", 
                "@target": "node573"
              }, 
              {
                "@id": "edge574", 
                "@length": 0.0144847, 
                "@source": "node573", 
                "@target": "node574"
              }, 
              {
                "@id": "edge575", 
                "@length": 0.0249768, 
                "@source": "node573", 
                "@target": "node575"
              }, 
              {
                "@id": "edge576", 
                "@length": 0.00973842, 
                "@source": "node575", 
                "@target": "node576"
              }, 
              {
                "@id": "edge577", 
                "@length": 0.0140357, 
                "@source": "node575", 
                "@target": "node577"
              }, 
              {
                "@id": "edge578", 
                "@length": 0.0097893, 
                "@source": "node572", 
                "@target": "node578"
              }, 
              {
                "@id": "edge579", 
                "@length": 0.112721, 
                "@source": "node578", 
                "@target": "node579"
              }, 
              {
                "@id": "edge580", 
                "@length": 0.0194923, 
                "@source": "node578", 
                "@target": "node580"
              }, 
              {
                "@id": "edge581", 
                "@length": 0.0981885, 
                "@source": "node580", 
                "@target": "node581"
              }, 
              {
                "@id": "edge582", 
                "@length": 0.0125807, 
                "@source": "node580", 
                "@target": "node582"
              }, 
              {
                "@id": "edge583", 
                "@length": 0.0146281, 
                "@source": "node582", 
                "@target": "node583"
              }, 
              {
                "@id": "edge584", 
                "@length": 0.0124316, 
                "@source": "node582", 
                "@target": "node584"
              }, 
              {
                "@id": "edge585", 
                "@length": 0.0121992, 
                "@source": "node571", 
                "@target": "node585"
              }, 
              {
                "@id": "edge586", 
                "@length": 0.00134303, 
                "@source": "node585", 
                "@target": "node586"
              }, 
              {
                "@id": "edge587", 
                "@length": 0.0481454, 
                "@source": "node586", 
                "@target": "node587"
              }, 
              {
                "@id": "edge588", 
                "@length": 0.08441, 
                "@source": "node586", 
                "@target": "node588"
              }, 
              {
                "@id": "edge589", 
                "@length": 0.00913222, 
                "@source": "node585", 
                "@target": "node589"
              }, 
              {
                "@id": "edge590", 
                "@length": 0.0665678, 
                "@source": "node589", 
                "@target": "node590"
              }, 
              {
                "@id": "edge591", 
                "@length": 0.0214392, 
                "@source": "node589", 
                "@target": "node591"
              }, 
              {
                "@id": "edge592", 
                "@length": 0.00228571, 
                "@source": "node591", 
                "@target": "node592"
              }, 
              {
                "@id": "edge593", 
                "@length": 0.00410058, 
                "@source": "node592", 
                "@target": "node593"
              }, 
              {
                "@id": "edge594", 
                "@length": 0.00208954, 
                "@source": "node592", 
                "@target": "node594"
              }, 
              {
                "@id": "edge595", 
                "@length": 1.32942e-06, 
                "@source": "node594", 
                "@target": "node595"
              }, 
              {
                "@id": "edge596", 
                "@length": 0.000349711, 
                "@source": "node594", 
                "@target": "node596"
              }, 
              {
                "@id": "edge597", 
                "@length": 0.00143538, 
                "@source": "node591", 
                "@target": "node597"
              }, 
              {
                "@id": "edge598", 
                "@length": 0.00611926, 
                "@source": "node597", 
                "@target": "node598"
              }, 
              {
                "@id": "edge599", 
                "@length": 0.00849728, 
                "@source": "node597", 
                "@target": "node599"
              }, 
              {
                "@id": "edge600", 
                "@length": 0.00336829, 
                "@source": "node599", 
                "@target": "node600"
              }, 
              {
                "@id": "edge601", 
                "@length": 0.000537049, 
                "@source": "node599", 
                "@target": "node601"
              }, 
              {
                "@id": "edge602", 
                "@length": 0.000717304, 
                "@source": "node601", 
                "@target": "node602"
              }, 
              {
                "@id": "edge603", 
                "@length": 0.0031855, 
                "@source": "node601", 
                "@target": "node603"
              }, 
              {
                "@id": "edge604", 
                "@length": 0.0118722, 
                "@source": "node528", 
                "@target": "node604"
              }, 
              {
                "@id": "edge605", 
                "@length": 0.0633532, 
                "@source": "node604", 
                "@target": "node605"
              }, 
              {
                "@id": "edge606", 
                "@length": 0.000458232, 
                "@source": "node605", 
                "@target": "node606"
              }, 
              {
                "@id": "edge607", 
                "@length": 0.000260969, 
                "@source": "node605", 
                "@target": "node607"
              }, 
              {
                "@id": "edge608", 
                "@length": 0.020121, 
                "@source": "node604", 
                "@target": "node608"
              }, 
              {
                "@id": "edge609", 
                "@length": 0.0515768, 
                "@source": "node608", 
                "@target": "node609"
              }, 
              {
                "@id": "edge610", 
                "@length": 0.00250007, 
                "@source": "node608", 
                "@target": "node610"
              }, 
              {
                "@id": "edge611", 
                "@length": 0.00511877, 
                "@source": "node610", 
                "@target": "node611"
              }, 
              {
                "@id": "edge612", 
                "@length": 0.0660234, 
                "@source": "node611", 
                "@target": "node612"
              }, 
              {
                "@id": "edge613", 
                "@length": 0.0353654, 
                "@source": "node611", 
                "@target": "node613"
              }, 
              {
                "@id": "edge614", 
                "@length": 0.00447074, 
                "@source": "node610", 
                "@target": "node614"
              }, 
              {
                "@id": "edge615", 
                "@length": 0.0228915, 
                "@source": "node614", 
                "@target": "node615"
              }, 
              {
                "@id": "edge616", 
                "@length": 0.00228436, 
                "@source": "node614", 
                "@target": "node616"
              }, 
              {
                "@id": "edge617", 
                "@length": 0.0326222, 
                "@source": "node616", 
                "@target": "node617"
              }, 
              {
                "@id": "edge618", 
                "@length": 0.0120654, 
                "@source": "node616", 
                "@target": "node618"
              }, 
              {
                "@id": "edge619", 
                "@length": 0.0223431, 
                "@source": "node618", 
                "@target": "node619"
              }, 
              {
                "@id": "edge620", 
                "@length": 0.112704, 
                "@source": "node618", 
                "@target": "node620"
              }, 
              {
                "@id": "edge621", 
                "@length": 0.0223835, 
                "@source": "node620", 
                "@target": "node621"
              }, 
              {
                "@id": "edge622", 
                "@length": 0.00498578, 
                "@source": "node621", 
                "@target": "node622"
              }, 
              {
                "@id": "edge623", 
                "@length": 0.00145141, 
                "@source": "node621", 
                "@target": "node623"
              }, 
              {
                "@id": "edge624", 
                "@length": 0.00093115, 
                "@source": "node623", 
                "@target": "node624"
              }, 
              {
                "@id": "edge625", 
                "@length": 0.00216019, 
                "@source": "node623", 
                "@target": "node625"
              }, 
              {
                "@id": "edge626", 
                "@length": 0.0033964, 
                "@source": "node620", 
                "@target": "node626"
              }, 
              {
                "@id": "edge627", 
                "@length": 0.0255839, 
                "@source": "node626", 
                "@target": "node627"
              }, 
              {
                "@id": "edge628", 
                "@length": 0.025238, 
                "@source": "node626", 
                "@target": "node628"
              }, 
              {
                "@id": "edge629", 
                "@length": 0.00754148, 
                "@source": "node628", 
                "@target": "node629"
              }, 
              {
                "@id": "edge630", 
                "@length": 0.00715914, 
                "@source": "node628", 
                "@target": "node630"
              }
            ], 
            "node": [
              {
                "@id": "node505", 
                "@root": true
              }, 
              {
                "@id": "node506", 
                "@otu": "otu128", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node507", 
                "@otu": "otu129", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node508"
              }, 
              {
                "@id": "node509", 
                "@otu": "otu130", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node510"
              }, 
              {
                "@id": "node511", 
                "@otu": "otu131", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node512"
              }, 
              {
                "@id": "node513"
              }, 
              {
                "@id": "node514", 
                "@otu": "otu132", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node515", 
                "@otu": "otu133", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node516"
              }, 
              {
                "@id": "node517", 
                "@otu": "otu134", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node518"
              }, 
              {
                "@id": "node519"
              }, 
              {
                "@id": "node520", 
                "@otu": "otu135", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node521"
              }, 
              {
                "@id": "node522"
              }, 
              {
                "@id": "node523", 
                "@otu": "otu136", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node524", 
                "@otu": "otu137", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node525"
              }, 
              {
                "@id": "node526", 
                "@otu": "otu138", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node527", 
                "@otu": "otu139", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node528"
              }, 
              {
                "@id": "node529"
              }, 
              {
                "@id": "node530"
              }, 
              {
                "@id": "node531", 
                "@otu": "otu140", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node532", 
                "@otu": "otu141", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node533"
              }, 
              {
                "@id": "node534", 
                "@otu": "otu142", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node535"
              }, 
              {
                "@id": "node536", 
                "@otu": "otu143", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node537"
              }, 
              {
                "@id": "node538"
              }, 
              {
                "@id": "node539", 
                "@otu": "otu144", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node540"
              }, 
              {
                "@id": "node541"
              }, 
              {
                "@id": "node542"
              }, 
              {
                "@id": "node543", 
                "@otu": "otu145", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node544"
              }, 
              {
                "@id": "node545", 
                "@otu": "otu146", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node546", 
                "@otu": "otu147", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node547"
              }, 
              {
                "@id": "node548", 
                "@otu": "otu148", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node549"
              }, 
              {
                "@id": "node550", 
                "@otu": "otu149", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node551"
              }, 
              {
                "@id": "node552", 
                "@otu": "otu150", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node553", 
                "@otu": "otu151", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node554"
              }, 
              {
                "@id": "node555"
              }, 
              {
                "@id": "node556", 
                "@otu": "otu152", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node557"
              }, 
              {
                "@id": "node558", 
                "@otu": "otu153", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node559", 
                "@otu": "otu154", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node560"
              }, 
              {
                "@id": "node561", 
                "@otu": "otu155", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node562"
              }, 
              {
                "@id": "node563", 
                "@otu": "otu156", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node564"
              }, 
              {
                "@id": "node565", 
                "@otu": "otu157", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node566"
              }, 
              {
                "@id": "node567", 
                "@otu": "otu158", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node568", 
                "@otu": "otu159", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node569"
              }, 
              {
                "@id": "node570", 
                "@otu": "otu160", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node571"
              }, 
              {
                "@id": "node572"
              }, 
              {
                "@id": "node573"
              }, 
              {
                "@id": "node574", 
                "@otu": "otu161", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node575"
              }, 
              {
                "@id": "node576", 
                "@otu": "otu162", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node577", 
                "@otu": "otu163", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node578"
              }, 
              {
                "@id": "node579", 
                "@otu": "otu164", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node580"
              }, 
              {
                "@id": "node581", 
                "@otu": "otu165", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node582"
              }, 
              {
                "@id": "node583", 
                "@otu": "otu166", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node584", 
                "@otu": "otu167", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node585"
              }, 
              {
                "@id": "node586"
              }, 
              {
                "@id": "node587", 
                "@otu": "otu168", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node588", 
                "@otu": "otu169", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node589"
              }, 
              {
                "@id": "node590", 
                "@otu": "otu170", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node591"
              }, 
              {
                "@id": "node592"
              }, 
              {
                "@id": "node593", 
                "@otu": "otu171", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node594"
              }, 
              {
                "@id": "node595", 
                "@otu": "otu172", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node596", 
                "@otu": "otu173", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node597"
              }, 
              {
                "@id": "node598", 
                "@otu": "otu174", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node599"
              }, 
              {
                "@id": "node600", 
                "@otu": "otu175", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node601"
              }, 
              {
                "@id": "node602", 
                "@otu": "otu176", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node603", 
                "@otu": "otu177", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node604"
              }, 
              {
                "@id": "node605"
              }, 
              {
                "@id": "node606", 
                "@otu": "otu178", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node607", 
                "@otu": "otu179", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node608"
              }, 
              {
                "@id": "node609", 
                "@otu": "otu180", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node610"
              }, 
              {
                "@id": "node611"
              }, 
              {
                "@id": "node612", 
                "@otu": "otu181", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node613", 
                "@otu": "otu182", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node614"
              }, 
              {
                "@id": "node615", 
                "@otu": "otu183", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node616"
              }, 
              {
                "@id": "node617", 
                "@otu": "otu184", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node618"
              }, 
              {
                "@id": "node619", 
                "@otu": "otu185", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node620"
              }, 
              {
                "@id": "node621"
              }, 
              {
                "@id": "node622", 
                "@otu": "otu186", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node623"
              }, 
              {
                "@id": "node624", 
                "@otu": "otu187", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node625", 
                "@otu": "otu188", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node626"
              }, 
              {
                "@id": "node627", 
                "@otu": "otu189", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node628"
              }, 
              {
                "@id": "node629", 
                "@otu": "otu190", 
                "^ot:isLeaf": true
              }, 
              {
                "@id": "node630", 
                "@otu": "otu191", 
                "^ot:isLeaf": true
              }
            ]
          }
        ]
      }
    ]
  }
}</pre>