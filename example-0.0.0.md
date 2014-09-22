<pre>
{
  "nexml": {
    "@about": "#study", 
    "@generator": "Phylografter nexml-json exporter", 
    "@id": "study", 
    "@nexml2json": "0.0.0", 
    "@nexmljson": "http://purl.org/opentree/nexson", 
    "@version": "0.9", 
    "@xmlns": {
      "$": "http://www.nexml.org/2009", 
      "nex": "http://www.nexml.org/2009", 
      "ot": "http://purl.org/opentree-terms#", 
      "xsd": "http://www.w3.org/2001/XMLSchema#", 
      "xsi": "http://www.w3.org/2001/XMLSchema-instance"
    }, 
    "meta": [
      {
        "@property": "ot:messages", 
        "@xsi:type": "nex:LiteralMeta", 
        "message": []
      }, 
      {
        "$": "Jansen, Robert K., Zhengqiu Cai, Linda A. Raubeson, Henry Daniell, Claude W. dePamphilis, James Leebens-Mack, Kai F. M\u00fcller, et al. 2007. Analysis of 81 genes from 64 plastid genomes resolves relationships in angiosperms and identifies genome-scale evolutionary patterns. Proceedings of the National Academy of Sciences 104, no. 49 (December 4): 19369 -19374. doi:10.1073/pnas.0709121104.", 
        "@datatype": "xsd:string", 
        "@property": "ot:studyPublicationReference", 
        "@xsi:type": "nex:LiteralMeta"
      }, 
      {
        "$": "Magnoliophyta", 
        "@datatype": "xsd:string", 
        "@property": "ot:focalCladeOTTTaxonName", 
        "@xsi:type": "nex:LiteralMeta"
      }, 
      {
        "$": "Rick Ree", 
        "@datatype": "xsd:string", 
        "@property": "ot:curatorName", 
        "@xsi:type": "nex:LiteralMeta"
      }, 
      {
        "$": 2007, 
        "@datatype": "xsd:int", 
        "@property": "ot:studyYear", 
        "@xsi:type": "nex:LiteralMeta"
      }, 
      {
        "@property": "ot:annotationEvents", 
        "@xsi:type": "nex:LiteralMeta", 
        "annotation": [
          {
            "@about": "#peyotl-validator-event", 
            "@description": "Open Tree NexSON validation", 
            "@id": "peyotl-validator-event", 
            "@passedChecks": true, 
            "@preserve": false, 
            "@wasAssociatedWithAgentId": "peyotl-validator", 
            "message": [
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
      {
        "$": "pg_10", 
        "@datatype": "xsd:string", 
        "@property": "ot:studyId", 
        "@xsi:type": "nex:LiteralMeta"
      }, 
      {
        "@href": "http://dx.doi.org/10.1073/pnas.0709121104", 
        "@rel": "ot:studyPublication", 
        "@xsi:type": "nex:ResourceMeta"
      }, 
      {
        "@property": "ot:agents", 
        "@xsi:type": "nex:LiteralMeta", 
        "agent": [
          {
            "@about": "#peyotl-validator", 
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
      {
        "$": 99252, 
        "@datatype": "xsd:int", 
        "@property": "ot:focalClade", 
        "@xsi:type": "nex:LiteralMeta"
      }
    ], 
    "otus": {
      "@about": "#otus10", 
      "@id": "otus10", 
      "otu": [
        {
          "@about": "#otu128", 
          "@id": "otu128", 
          "meta": [
            {
              "$": 99238, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Cycas", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Cycas", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu129", 
          "@id": "otu129", 
          "meta": [
            {
              "$": 950165, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ginkgo", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ginkgo", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu130", 
          "@id": "otu130", 
          "meta": [
            {
              "$": 771683, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Pinus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Pinus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu131", 
          "@id": "otu131", 
          "meta": [
            {
              "$": 303952, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Amborella", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Amborella", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu132", 
          "@id": "otu132", 
          "meta": [
            {
              "$": 583532, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nuphar", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nuphar", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu133", 
          "@id": "otu133", 
          "meta": [
            {
              "$": 583523, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nymphaea", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nymphaea", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu134", 
          "@id": "otu134", 
          "meta": [
            {
              "$": 35784, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Illicium", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Illicium", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu135", 
          "@id": "otu135", 
          "meta": [
            {
              "$": 815629, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Chloranthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Chloranthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu136", 
          "@id": "otu136", 
          "meta": [
            {
              "$": 930002, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Calycanthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Calycanthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu137", 
          "@id": "otu137", 
          "meta": [
            {
              "$": 863069, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Liriodendron", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Liriodendron", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu138", 
          "@id": "otu138", 
          "meta": [
            {
              "$": 777323, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Drimys", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Drimys", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu139", 
          "@id": "otu139", 
          "meta": [
            {
              "$": 283089, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Piper", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Piper", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu140", 
          "@id": "otu140", 
          "meta": [
            {
              "$": 681927, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nandina", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nandina", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu141", 
          "@id": "otu141", 
          "meta": [
            {
              "$": 387812, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ranunculus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ranunculus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu142", 
          "@id": "otu142", 
          "meta": [
            {
              "$": 62539, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Platanus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Platanus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu143", 
          "@id": "otu143", 
          "meta": [
            {
              "$": 1000250, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Buxus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Buxus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu144", 
          "@id": "otu144", 
          "meta": [
            {
              "$": 329893, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Vitis", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Vitis", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu145", 
          "@id": "otu145", 
          "meta": [
            {
              "$": 372825, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Pelargonium", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Pelargonium", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu146", 
          "@id": "otu146", 
          "meta": [
            {
              "$": 1015498, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Eucalyptus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Eucalyptus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu147", 
          "@id": "otu147", 
          "meta": [
            {
              "$": 1015472, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Oenothera", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Oenothera", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu148", 
          "@id": "otu148", 
          "meta": [
            {
              "$": 929678, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Citrus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Citrus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu149", 
          "@id": "otu149", 
          "meta": [
            {
              "$": 800239, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Gossypium", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Gossypium", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu150", 
          "@id": "otu150", 
          "meta": [
            {
              "$": 309275, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Arabidopsis", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Arabidopsis", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu151", 
          "@id": "otu151", 
          "meta": [
            {
              "$": 309288, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Brassica", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Brassica", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu152", 
          "@id": "otu152", 
          "meta": [
            {
              "$": 339367, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Manihot", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Manihot", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu153", 
          "@id": "otu153", 
          "meta": [
            {
              "$": 530199, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Passiflora", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Passiflora", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu154", 
          "@id": "otu154", 
          "meta": [
            {
              "$": 530178, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Populus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Populus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu155", 
          "@id": "otu155", 
          "meta": [
            {
              "$": 1006254, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Cucumis", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Cucumis", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu156", 
          "@id": "otu156", 
          "meta": [
            {
              "$": 658501, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Morus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Morus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu157", 
          "@id": "otu157", 
          "meta": [
            {
              "$": 459704, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Glycine", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Glycine", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu158", 
          "@id": "otu158", 
          "meta": [
            {
              "$": 879017, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Lotus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Lotus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu159", 
          "@id": "otu159", 
          "meta": [
            {
              "$": 1086823, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Medicago", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Medicago", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu160", 
          "@id": "otu160", 
          "meta": [
            {
              "$": 317799, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Spinacia", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Spinacia", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu161", 
          "@id": "otu161", 
          "meta": [
            {
              "$": 524072, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Panax", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Panax", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu162", 
          "@id": "otu162", 
          "meta": [
            {
              "$": 77698, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Anethum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Anethum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu163", 
          "@id": "otu163", 
          "meta": [
            {
              "$": 372841, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Daucus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Daucus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu164", 
          "@id": "otu164", 
          "meta": [
            {
              "$": 177499, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Trachelium", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Trachelium", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu165", 
          "@id": "otu165", 
          "meta": [
            {
              "$": 126701, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Scaevola", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Scaevola", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu166", 
          "@id": "otu166", 
          "meta": [
            {
              "$": 515718, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Helianthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Helianthus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu167", 
          "@id": "otu167", 
          "meta": [
            {
              "$": 515705, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Lactuca", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Lactuca", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu168", 
          "@id": "otu168", 
          "meta": [
            {
              "$": 1001054, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Coffea", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Coffea", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu169", 
          "@id": "otu169", 
          "meta": [
            {
              "$": 23725, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Jasminum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Jasminum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu170", 
          "@id": "otu170", 
          "meta": [
            {
              "$": 494853, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ipomoea", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Ipomoea", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu171", 
          "@id": "otu171", 
          "meta": [
            {
              "$": 967556, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nictom", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nicotiana tomentosa", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu172", 
          "@id": "otu172", 
          "meta": [
            {
              "$": 222794, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nicsyl", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nicotiana sylvestris", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu173", 
          "@id": "otu173", 
          "meta": [
            {
              "$": 222787, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nictab", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Nicotiana tabacum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu174", 
          "@id": "otu174", 
          "meta": [
            {
              "$": 543092, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Atropa", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Atropa", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu175", 
          "@id": "otu175", 
          "meta": [
            {
              "$": 378964, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Sollyc", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Solanum lycopersicum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu176", 
          "@id": "otu176", 
          "meta": [
            {
              "$": 475230, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Solbul", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Solanum bulbocastanum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu177", 
          "@id": "otu177", 
          "meta": [
            {
              "$": 494835, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Soltub", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Solanum tuberosum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu178", 
          "@id": "otu178", 
          "meta": [
            {
              "$": 889466, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Acoamer", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Acorus americanus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu179", 
          "@id": "otu179", 
          "meta": [
            {
              "$": 1008193, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Acocal", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Acorus calamus", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu180", 
          "@id": "otu180", 
          "meta": [
            {
              "$": 781622, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Dioscorea", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Dioscorea", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu181", 
          "@id": "otu181", 
          "meta": [
            {
              "$": 995670, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Phalaenopsis", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Phalaenopsis", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu182", 
          "@id": "otu182", 
          "meta": [
            {
              "$": 548110, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Yucca", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Yucca", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu183", 
          "@id": "otu183", 
          "meta": [
            {
              "$": 891126, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Elaeis", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Elaeis", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu184", 
          "@id": "otu184", 
          "meta": [
            {
              "$": 207473, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Musa", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Musa", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu185", 
          "@id": "otu185", 
          "meta": [
            {
              "$": 613197, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Typha", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Typha", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu186", 
          "@id": "otu186", 
          "meta": [
            {
              "$": 605186, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Zea", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Zea", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu187", 
          "@id": "otu187", 
          "meta": [
            {
              "$": 1079469, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Saccharum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Saccharum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu188", 
          "@id": "otu188", 
          "meta": [
            {
              "$": 553001, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Sorghum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Sorghum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu189", 
          "@id": "otu189", 
          "meta": [
            {
              "$": 135764, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Oryza", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Oryza", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu190", 
          "@id": "otu190", 
          "meta": [
            {
              "$": 649371, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Hordeum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Hordeum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }, 
        {
          "@about": "#otu191", 
          "@id": "otu191", 
          "meta": [
            {
              "$": 31937, 
              "@datatype": "xsd:int", 
              "@property": "ot:ottId", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Triticum", 
              "@datatype": "xsd:string", 
              "@property": "ot:originalLabel", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "Triticum", 
              "@datatype": "xsd:string", 
              "@property": "ot:ottTaxonName", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ]
        }
      ]
    }, 
    "trees": {
      "@about": "#trees10", 
      "@id": "trees10", 
      "@otus": "otus10", 
      "tree": [
        {
          "@about": "#tree3", 
          "@id": "tree3", 
          "@xsi:type": "nex:FloatTree", 
          "edge": [
            {
              "@about": "#edge506", 
              "@id": "edge506", 
              "@length": 0.0657474, 
              "@source": "node505", 
              "@target": "node506"
            }, 
            {
              "@about": "#edge507", 
              "@id": "edge507", 
              "@length": 0.0647205, 
              "@source": "node505", 
              "@target": "node507"
            }, 
            {
              "@about": "#edge508", 
              "@id": "edge508", 
              "@length": 0.0206847, 
              "@source": "node505", 
              "@target": "node508"
            }, 
            {
              "@about": "#edge509", 
              "@id": "edge509", 
              "@length": 0.14214, 
              "@source": "node508", 
              "@target": "node509"
            }, 
            {
              "@about": "#edge510", 
              "@id": "edge510", 
              "@length": 0.205147, 
              "@source": "node508", 
              "@target": "node510"
            }, 
            {
              "@about": "#edge511", 
              "@id": "edge511", 
              "@length": 0.0485924, 
              "@source": "node510", 
              "@target": "node511"
            }, 
            {
              "@about": "#edge512", 
              "@id": "edge512", 
              "@length": 0.00643653, 
              "@source": "node510", 
              "@target": "node512"
            }, 
            {
              "@about": "#edge513", 
              "@id": "edge513", 
              "@length": 0.0465494, 
              "@source": "node512", 
              "@target": "node513"
            }, 
            {
              "@about": "#edge514", 
              "@id": "edge514", 
              "@length": 0.00872212, 
              "@source": "node513", 
              "@target": "node514"
            }, 
            {
              "@about": "#edge515", 
              "@id": "edge515", 
              "@length": 0.0142822, 
              "@source": "node513", 
              "@target": "node515"
            }, 
            {
              "@about": "#edge516", 
              "@id": "edge516", 
              "@length": 0.0088777, 
              "@source": "node512", 
              "@target": "node516"
            }, 
            {
              "@about": "#edge517", 
              "@id": "edge517", 
              "@length": 0.0411084, 
              "@source": "node516", 
              "@target": "node517"
            }, 
            {
              "@about": "#edge518", 
              "@id": "edge518", 
              "@length": 0.0119553, 
              "@source": "node516", 
              "@target": "node518"
            }, 
            {
              "@about": "#edge519", 
              "@id": "edge519", 
              "@length": 0.000876523, 
              "@source": "node518", 
              "@target": "node519"
            }, 
            {
              "@about": "#edge520", 
              "@id": "edge520", 
              "@length": 0.032912, 
              "@source": "node519", 
              "@target": "node520"
            }, 
            {
              "@about": "#edge521", 
              "@id": "edge521", 
              "@length": 0.00387395, 
              "@source": "node519", 
              "@target": "node521"
            }, 
            {
              "@about": "#edge522", 
              "@id": "edge522", 
              "@length": 0.00272434, 
              "@source": "node521", 
              "@target": "node522"
            }, 
            {
              "@about": "#edge523", 
              "@id": "edge523", 
              "@length": 0.0343181, 
              "@source": "node522", 
              "@target": "node523"
            }, 
            {
              "@about": "#edge524", 
              "@id": "edge524", 
              "@length": 0.015671, 
              "@source": "node522", 
              "@target": "node524"
            }, 
            {
              "@about": "#edge525", 
              "@id": "edge525", 
              "@length": 0.00378606, 
              "@source": "node521", 
              "@target": "node525"
            }, 
            {
              "@about": "#edge526", 
              "@id": "edge526", 
              "@length": 0.0262401, 
              "@source": "node525", 
              "@target": "node526"
            }, 
            {
              "@about": "#edge527", 
              "@id": "edge527", 
              "@length": 0.0916455, 
              "@source": "node525", 
              "@target": "node527"
            }, 
            {
              "@about": "#edge528", 
              "@id": "edge528", 
              "@length": 0.00115635, 
              "@source": "node518", 
              "@target": "node528"
            }, 
            {
              "@about": "#edge529", 
              "@id": "edge529", 
              "@length": 0.0178253, 
              "@source": "node528", 
              "@target": "node529"
            }, 
            {
              "@about": "#edge530", 
              "@id": "edge530", 
              "@length": 0.0161044, 
              "@source": "node529", 
              "@target": "node530"
            }, 
            {
              "@about": "#edge531", 
              "@id": "edge531", 
              "@length": 0.0368063, 
              "@source": "node530", 
              "@target": "node531"
            }, 
            {
              "@about": "#edge532", 
              "@id": "edge532", 
              "@length": 0.0642401, 
              "@source": "node530", 
              "@target": "node532"
            }, 
            {
              "@about": "#edge533", 
              "@id": "edge533", 
              "@length": 0.00282691, 
              "@source": "node529", 
              "@target": "node533"
            }, 
            {
              "@about": "#edge534", 
              "@id": "edge534", 
              "@length": 0.0306161, 
              "@source": "node533", 
              "@target": "node534"
            }, 
            {
              "@about": "#edge535", 
              "@id": "edge535", 
              "@length": 0.00475905, 
              "@source": "node533", 
              "@target": "node535"
            }, 
            {
              "@about": "#edge536", 
              "@id": "edge536", 
              "@length": 0.0293763, 
              "@source": "node535", 
              "@target": "node536"
            }, 
            {
              "@about": "#edge537", 
              "@id": "edge537", 
              "@length": 0.0196416, 
              "@source": "node535", 
              "@target": "node537"
            }, 
            {
              "@about": "#edge538", 
              "@id": "edge538", 
              "@length": 0.00199661, 
              "@source": "node537", 
              "@target": "node538"
            }, 
            {
              "@about": "#edge539", 
              "@id": "edge539", 
              "@length": 0.0307501, 
              "@source": "node538", 
              "@target": "node539"
            }, 
            {
              "@about": "#edge540", 
              "@id": "edge540", 
              "@length": 0.00835193, 
              "@source": "node538", 
              "@target": "node540"
            }, 
            {
              "@about": "#edge541", 
              "@id": "edge541", 
              "@length": 0.0021321, 
              "@source": "node540", 
              "@target": "node541"
            }, 
            {
              "@about": "#edge542", 
              "@id": "edge542", 
              "@length": 0.00140932, 
              "@source": "node541", 
              "@target": "node542"
            }, 
            {
              "@about": "#edge543", 
              "@id": "edge543", 
              "@length": 0.159258, 
              "@source": "node542", 
              "@target": "node543"
            }, 
            {
              "@about": "#edge544", 
              "@id": "edge544", 
              "@length": 0.017864, 
              "@source": "node542", 
              "@target": "node544"
            }, 
            {
              "@about": "#edge545", 
              "@id": "edge545", 
              "@length": 0.0249315, 
              "@source": "node544", 
              "@target": "node545"
            }, 
            {
              "@about": "#edge546", 
              "@id": "edge546", 
              "@length": 0.0771931, 
              "@source": "node544", 
              "@target": "node546"
            }, 
            {
              "@about": "#edge547", 
              "@id": "edge547", 
              "@length": 0.00677132, 
              "@source": "node541", 
              "@target": "node547"
            }, 
            {
              "@about": "#edge548", 
              "@id": "edge548", 
              "@length": 0.0617219, 
              "@source": "node547", 
              "@target": "node548"
            }, 
            {
              "@about": "#edge549", 
              "@id": "edge549", 
              "@length": 0.0067508, 
              "@source": "node547", 
              "@target": "node549"
            }, 
            {
              "@about": "#edge550", 
              "@id": "edge550", 
              "@length": 0.0419048, 
              "@source": "node549", 
              "@target": "node550"
            }, 
            {
              "@about": "#edge551", 
              "@id": "edge551", 
              "@length": 0.0707685, 
              "@source": "node549", 
              "@target": "node551"
            }, 
            {
              "@about": "#edge552", 
              "@id": "edge552", 
              "@length": 0.0153794, 
              "@source": "node551", 
              "@target": "node552"
            }, 
            {
              "@about": "#edge553", 
              "@id": "edge553", 
              "@length": 0.0162228, 
              "@source": "node551", 
              "@target": "node553"
            }, 
            {
              "@about": "#edge554", 
              "@id": "edge554", 
              "@length": 0.00338555, 
              "@source": "node540", 
              "@target": "node554"
            }, 
            {
              "@about": "#edge555", 
              "@id": "edge555", 
              "@length": 0.0426453, 
              "@source": "node554", 
              "@target": "node555"
            }, 
            {
              "@about": "#edge556", 
              "@id": "edge556", 
              "@length": 0.0438017, 
              "@source": "node555", 
              "@target": "node556"
            }, 
            {
              "@about": "#edge557", 
              "@id": "edge557", 
              "@length": 0.0244697, 
              "@source": "node555", 
              "@target": "node557"
            }, 
            {
              "@about": "#edge558", 
              "@id": "edge558", 
              "@length": 0.0965723, 
              "@source": "node557", 
              "@target": "node558"
            }, 
            {
              "@about": "#edge559", 
              "@id": "edge559", 
              "@length": 0.101561, 
              "@source": "node557", 
              "@target": "node559"
            }, 
            {
              "@about": "#edge560", 
              "@id": "edge560", 
              "@length": 0.00576215, 
              "@source": "node554", 
              "@target": "node560"
            }, 
            {
              "@about": "#edge561", 
              "@id": "edge561", 
              "@length": 0.0625564, 
              "@source": "node560", 
              "@target": "node561"
            }, 
            {
              "@about": "#edge562", 
              "@id": "edge562", 
              "@length": 0.00355391, 
              "@source": "node560", 
              "@target": "node562"
            }, 
            {
              "@about": "#edge563", 
              "@id": "edge563", 
              "@length": 0.0596976, 
              "@source": "node562", 
              "@target": "node563"
            }, 
            {
              "@about": "#edge564", 
              "@id": "edge564", 
              "@length": 0.0438239, 
              "@source": "node562", 
              "@target": "node564"
            }, 
            {
              "@about": "#edge565", 
              "@id": "edge565", 
              "@length": 0.058871, 
              "@source": "node564", 
              "@target": "node565"
            }, 
            {
              "@about": "#edge566", 
              "@id": "edge566", 
              "@length": 0.00953982, 
              "@source": "node564", 
              "@target": "node566"
            }, 
            {
              "@about": "#edge567", 
              "@id": "edge567", 
              "@length": 0.0507451, 
              "@source": "node566", 
              "@target": "node567"
            }, 
            {
              "@about": "#edge568", 
              "@id": "edge568", 
              "@length": 0.075356, 
              "@source": "node566", 
              "@target": "node568"
            }, 
            {
              "@about": "#edge569", 
              "@id": "edge569", 
              "@length": 0.00488245, 
              "@source": "node537", 
              "@target": "node569"
            }, 
            {
              "@about": "#edge570", 
              "@id": "edge570", 
              "@length": 0.0858693, 
              "@source": "node569", 
              "@target": "node570"
            }, 
            {
              "@about": "#edge571", 
              "@id": "edge571", 
              "@length": 0.0151607, 
              "@source": "node569", 
              "@target": "node571"
            }, 
            {
              "@about": "#edge572", 
              "@id": "edge572", 
              "@length": 0.00669444, 
              "@source": "node571", 
              "@target": "node572"
            }, 
            {
              "@about": "#edge573", 
              "@id": "edge573", 
              "@length": 0.0136815, 
              "@source": "node572", 
              "@target": "node573"
            }, 
            {
              "@about": "#edge574", 
              "@id": "edge574", 
              "@length": 0.0144847, 
              "@source": "node573", 
              "@target": "node574"
            }, 
            {
              "@about": "#edge575", 
              "@id": "edge575", 
              "@length": 0.0249768, 
              "@source": "node573", 
              "@target": "node575"
            }, 
            {
              "@about": "#edge576", 
              "@id": "edge576", 
              "@length": 0.00973842, 
              "@source": "node575", 
              "@target": "node576"
            }, 
            {
              "@about": "#edge577", 
              "@id": "edge577", 
              "@length": 0.0140357, 
              "@source": "node575", 
              "@target": "node577"
            }, 
            {
              "@about": "#edge578", 
              "@id": "edge578", 
              "@length": 0.0097893, 
              "@source": "node572", 
              "@target": "node578"
            }, 
            {
              "@about": "#edge579", 
              "@id": "edge579", 
              "@length": 0.112721, 
              "@source": "node578", 
              "@target": "node579"
            }, 
            {
              "@about": "#edge580", 
              "@id": "edge580", 
              "@length": 0.0194923, 
              "@source": "node578", 
              "@target": "node580"
            }, 
            {
              "@about": "#edge581", 
              "@id": "edge581", 
              "@length": 0.0981885, 
              "@source": "node580", 
              "@target": "node581"
            }, 
            {
              "@about": "#edge582", 
              "@id": "edge582", 
              "@length": 0.0125807, 
              "@source": "node580", 
              "@target": "node582"
            }, 
            {
              "@about": "#edge583", 
              "@id": "edge583", 
              "@length": 0.0146281, 
              "@source": "node582", 
              "@target": "node583"
            }, 
            {
              "@about": "#edge584", 
              "@id": "edge584", 
              "@length": 0.0124316, 
              "@source": "node582", 
              "@target": "node584"
            }, 
            {
              "@about": "#edge585", 
              "@id": "edge585", 
              "@length": 0.0121992, 
              "@source": "node571", 
              "@target": "node585"
            }, 
            {
              "@about": "#edge586", 
              "@id": "edge586", 
              "@length": 0.00134303, 
              "@source": "node585", 
              "@target": "node586"
            }, 
            {
              "@about": "#edge587", 
              "@id": "edge587", 
              "@length": 0.0481454, 
              "@source": "node586", 
              "@target": "node587"
            }, 
            {
              "@about": "#edge588", 
              "@id": "edge588", 
              "@length": 0.08441, 
              "@source": "node586", 
              "@target": "node588"
            }, 
            {
              "@about": "#edge589", 
              "@id": "edge589", 
              "@length": 0.00913222, 
              "@source": "node585", 
              "@target": "node589"
            }, 
            {
              "@about": "#edge590", 
              "@id": "edge590", 
              "@length": 0.0665678, 
              "@source": "node589", 
              "@target": "node590"
            }, 
            {
              "@about": "#edge591", 
              "@id": "edge591", 
              "@length": 0.0214392, 
              "@source": "node589", 
              "@target": "node591"
            }, 
            {
              "@about": "#edge592", 
              "@id": "edge592", 
              "@length": 0.00228571, 
              "@source": "node591", 
              "@target": "node592"
            }, 
            {
              "@about": "#edge593", 
              "@id": "edge593", 
              "@length": 0.00410058, 
              "@source": "node592", 
              "@target": "node593"
            }, 
            {
              "@about": "#edge594", 
              "@id": "edge594", 
              "@length": 0.00208954, 
              "@source": "node592", 
              "@target": "node594"
            }, 
            {
              "@about": "#edge595", 
              "@id": "edge595", 
              "@length": 1.32942e-06, 
              "@source": "node594", 
              "@target": "node595"
            }, 
            {
              "@about": "#edge596", 
              "@id": "edge596", 
              "@length": 0.000349711, 
              "@source": "node594", 
              "@target": "node596"
            }, 
            {
              "@about": "#edge597", 
              "@id": "edge597", 
              "@length": 0.00143538, 
              "@source": "node591", 
              "@target": "node597"
            }, 
            {
              "@about": "#edge598", 
              "@id": "edge598", 
              "@length": 0.00611926, 
              "@source": "node597", 
              "@target": "node598"
            }, 
            {
              "@about": "#edge599", 
              "@id": "edge599", 
              "@length": 0.00849728, 
              "@source": "node597", 
              "@target": "node599"
            }, 
            {
              "@about": "#edge600", 
              "@id": "edge600", 
              "@length": 0.00336829, 
              "@source": "node599", 
              "@target": "node600"
            }, 
            {
              "@about": "#edge601", 
              "@id": "edge601", 
              "@length": 0.000537049, 
              "@source": "node599", 
              "@target": "node601"
            }, 
            {
              "@about": "#edge602", 
              "@id": "edge602", 
              "@length": 0.000717304, 
              "@source": "node601", 
              "@target": "node602"
            }, 
            {
              "@about": "#edge603", 
              "@id": "edge603", 
              "@length": 0.0031855, 
              "@source": "node601", 
              "@target": "node603"
            }, 
            {
              "@about": "#edge604", 
              "@id": "edge604", 
              "@length": 0.0118722, 
              "@source": "node528", 
              "@target": "node604"
            }, 
            {
              "@about": "#edge605", 
              "@id": "edge605", 
              "@length": 0.0633532, 
              "@source": "node604", 
              "@target": "node605"
            }, 
            {
              "@about": "#edge606", 
              "@id": "edge606", 
              "@length": 0.000458232, 
              "@source": "node605", 
              "@target": "node606"
            }, 
            {
              "@about": "#edge607", 
              "@id": "edge607", 
              "@length": 0.000260969, 
              "@source": "node605", 
              "@target": "node607"
            }, 
            {
              "@about": "#edge608", 
              "@id": "edge608", 
              "@length": 0.020121, 
              "@source": "node604", 
              "@target": "node608"
            }, 
            {
              "@about": "#edge609", 
              "@id": "edge609", 
              "@length": 0.0515768, 
              "@source": "node608", 
              "@target": "node609"
            }, 
            {
              "@about": "#edge610", 
              "@id": "edge610", 
              "@length": 0.00250007, 
              "@source": "node608", 
              "@target": "node610"
            }, 
            {
              "@about": "#edge611", 
              "@id": "edge611", 
              "@length": 0.00511877, 
              "@source": "node610", 
              "@target": "node611"
            }, 
            {
              "@about": "#edge612", 
              "@id": "edge612", 
              "@length": 0.0660234, 
              "@source": "node611", 
              "@target": "node612"
            }, 
            {
              "@about": "#edge613", 
              "@id": "edge613", 
              "@length": 0.0353654, 
              "@source": "node611", 
              "@target": "node613"
            }, 
            {
              "@about": "#edge614", 
              "@id": "edge614", 
              "@length": 0.00447074, 
              "@source": "node610", 
              "@target": "node614"
            }, 
            {
              "@about": "#edge615", 
              "@id": "edge615", 
              "@length": 0.0228915, 
              "@source": "node614", 
              "@target": "node615"
            }, 
            {
              "@about": "#edge616", 
              "@id": "edge616", 
              "@length": 0.00228436, 
              "@source": "node614", 
              "@target": "node616"
            }, 
            {
              "@about": "#edge617", 
              "@id": "edge617", 
              "@length": 0.0326222, 
              "@source": "node616", 
              "@target": "node617"
            }, 
            {
              "@about": "#edge618", 
              "@id": "edge618", 
              "@length": 0.0120654, 
              "@source": "node616", 
              "@target": "node618"
            }, 
            {
              "@about": "#edge619", 
              "@id": "edge619", 
              "@length": 0.0223431, 
              "@source": "node618", 
              "@target": "node619"
            }, 
            {
              "@about": "#edge620", 
              "@id": "edge620", 
              "@length": 0.112704, 
              "@source": "node618", 
              "@target": "node620"
            }, 
            {
              "@about": "#edge621", 
              "@id": "edge621", 
              "@length": 0.0223835, 
              "@source": "node620", 
              "@target": "node621"
            }, 
            {
              "@about": "#edge622", 
              "@id": "edge622", 
              "@length": 0.00498578, 
              "@source": "node621", 
              "@target": "node622"
            }, 
            {
              "@about": "#edge623", 
              "@id": "edge623", 
              "@length": 0.00145141, 
              "@source": "node621", 
              "@target": "node623"
            }, 
            {
              "@about": "#edge624", 
              "@id": "edge624", 
              "@length": 0.00093115, 
              "@source": "node623", 
              "@target": "node624"
            }, 
            {
              "@about": "#edge625", 
              "@id": "edge625", 
              "@length": 0.00216019, 
              "@source": "node623", 
              "@target": "node625"
            }, 
            {
              "@about": "#edge626", 
              "@id": "edge626", 
              "@length": 0.0033964, 
              "@source": "node620", 
              "@target": "node626"
            }, 
            {
              "@about": "#edge627", 
              "@id": "edge627", 
              "@length": 0.0255839, 
              "@source": "node626", 
              "@target": "node627"
            }, 
            {
              "@about": "#edge628", 
              "@id": "edge628", 
              "@length": 0.025238, 
              "@source": "node626", 
              "@target": "node628"
            }, 
            {
              "@about": "#edge629", 
              "@id": "edge629", 
              "@length": 0.00754148, 
              "@source": "node628", 
              "@target": "node629"
            }, 
            {
              "@about": "#edge630", 
              "@id": "edge630", 
              "@length": 0.00715914, 
              "@source": "node628", 
              "@target": "node630"
            }
          ], 
          "meta": [
            {
              "$": "ML bootstrap consensus", 
              "@datatype": "xsd:string", 
              "@property": "ot:curatedType", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "node510", 
              "@datatype": "xsd:string", 
              "@property": "ot:inGroupClade", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "", 
              "@datatype": "xsd:string", 
              "@property": "ot:specifiedRoot", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "", 
              "@datatype": "xsd:string", 
              "@property": "ot:outGroupEdge", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "", 
              "@datatype": "xsd:string", 
              "@property": "ot:branchLengthTimeUnit", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "", 
              "@datatype": "xsd:string", 
              "@property": "ot:branchLengthDescription", 
              "@xsi:type": "nex:LiteralMeta"
            }, 
            {
              "$": "ot:substitutionCount", 
              "@datatype": "xsd:string", 
              "@property": "ot:branchLengthMode", 
              "@xsi:type": "nex:LiteralMeta"
            }
          ], 
          "node": [
            {
              "@about": "#node505", 
              "@id": "node505", 
              "@root": true
            }, 
            {
              "@about": "#node506", 
              "@id": "node506", 
              "@otu": "otu128", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node507", 
              "@id": "node507", 
              "@otu": "otu129", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node508", 
              "@id": "node508"
            }, 
            {
              "@about": "#node509", 
              "@id": "node509", 
              "@otu": "otu130", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node510", 
              "@id": "node510"
            }, 
            {
              "@about": "#node511", 
              "@id": "node511", 
              "@otu": "otu131", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node512", 
              "@id": "node512"
            }, 
            {
              "@about": "#node513", 
              "@id": "node513"
            }, 
            {
              "@about": "#node514", 
              "@id": "node514", 
              "@otu": "otu132", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node515", 
              "@id": "node515", 
              "@otu": "otu133", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node516", 
              "@id": "node516"
            }, 
            {
              "@about": "#node517", 
              "@id": "node517", 
              "@otu": "otu134", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node518", 
              "@id": "node518"
            }, 
            {
              "@about": "#node519", 
              "@id": "node519"
            }, 
            {
              "@about": "#node520", 
              "@id": "node520", 
              "@otu": "otu135", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node521", 
              "@id": "node521"
            }, 
            {
              "@about": "#node522", 
              "@id": "node522"
            }, 
            {
              "@about": "#node523", 
              "@id": "node523", 
              "@otu": "otu136", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node524", 
              "@id": "node524", 
              "@otu": "otu137", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node525", 
              "@id": "node525"
            }, 
            {
              "@about": "#node526", 
              "@id": "node526", 
              "@otu": "otu138", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node527", 
              "@id": "node527", 
              "@otu": "otu139", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node528", 
              "@id": "node528"
            }, 
            {
              "@about": "#node529", 
              "@id": "node529"
            }, 
            {
              "@about": "#node530", 
              "@id": "node530"
            }, 
            {
              "@about": "#node531", 
              "@id": "node531", 
              "@otu": "otu140", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node532", 
              "@id": "node532", 
              "@otu": "otu141", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node533", 
              "@id": "node533"
            }, 
            {
              "@about": "#node534", 
              "@id": "node534", 
              "@otu": "otu142", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node535", 
              "@id": "node535"
            }, 
            {
              "@about": "#node536", 
              "@id": "node536", 
              "@otu": "otu143", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node537", 
              "@id": "node537"
            }, 
            {
              "@about": "#node538", 
              "@id": "node538"
            }, 
            {
              "@about": "#node539", 
              "@id": "node539", 
              "@otu": "otu144", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node540", 
              "@id": "node540"
            }, 
            {
              "@about": "#node541", 
              "@id": "node541"
            }, 
            {
              "@about": "#node542", 
              "@id": "node542"
            }, 
            {
              "@about": "#node543", 
              "@id": "node543", 
              "@otu": "otu145", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node544", 
              "@id": "node544"
            }, 
            {
              "@about": "#node545", 
              "@id": "node545", 
              "@otu": "otu146", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node546", 
              "@id": "node546", 
              "@otu": "otu147", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node547", 
              "@id": "node547"
            }, 
            {
              "@about": "#node548", 
              "@id": "node548", 
              "@otu": "otu148", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node549", 
              "@id": "node549"
            }, 
            {
              "@about": "#node550", 
              "@id": "node550", 
              "@otu": "otu149", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node551", 
              "@id": "node551"
            }, 
            {
              "@about": "#node552", 
              "@id": "node552", 
              "@otu": "otu150", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node553", 
              "@id": "node553", 
              "@otu": "otu151", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node554", 
              "@id": "node554"
            }, 
            {
              "@about": "#node555", 
              "@id": "node555"
            }, 
            {
              "@about": "#node556", 
              "@id": "node556", 
              "@otu": "otu152", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node557", 
              "@id": "node557"
            }, 
            {
              "@about": "#node558", 
              "@id": "node558", 
              "@otu": "otu153", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node559", 
              "@id": "node559", 
              "@otu": "otu154", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node560", 
              "@id": "node560"
            }, 
            {
              "@about": "#node561", 
              "@id": "node561", 
              "@otu": "otu155", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node562", 
              "@id": "node562"
            }, 
            {
              "@about": "#node563", 
              "@id": "node563", 
              "@otu": "otu156", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node564", 
              "@id": "node564"
            }, 
            {
              "@about": "#node565", 
              "@id": "node565", 
              "@otu": "otu157", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node566", 
              "@id": "node566"
            }, 
            {
              "@about": "#node567", 
              "@id": "node567", 
              "@otu": "otu158", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node568", 
              "@id": "node568", 
              "@otu": "otu159", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node569", 
              "@id": "node569"
            }, 
            {
              "@about": "#node570", 
              "@id": "node570", 
              "@otu": "otu160", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node571", 
              "@id": "node571"
            }, 
            {
              "@about": "#node572", 
              "@id": "node572"
            }, 
            {
              "@about": "#node573", 
              "@id": "node573"
            }, 
            {
              "@about": "#node574", 
              "@id": "node574", 
              "@otu": "otu161", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node575", 
              "@id": "node575"
            }, 
            {
              "@about": "#node576", 
              "@id": "node576", 
              "@otu": "otu162", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node577", 
              "@id": "node577", 
              "@otu": "otu163", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node578", 
              "@id": "node578"
            }, 
            {
              "@about": "#node579", 
              "@id": "node579", 
              "@otu": "otu164", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node580", 
              "@id": "node580"
            }, 
            {
              "@about": "#node581", 
              "@id": "node581", 
              "@otu": "otu165", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node582", 
              "@id": "node582"
            }, 
            {
              "@about": "#node583", 
              "@id": "node583", 
              "@otu": "otu166", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node584", 
              "@id": "node584", 
              "@otu": "otu167", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node585", 
              "@id": "node585"
            }, 
            {
              "@about": "#node586", 
              "@id": "node586"
            }, 
            {
              "@about": "#node587", 
              "@id": "node587", 
              "@otu": "otu168", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node588", 
              "@id": "node588", 
              "@otu": "otu169", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node589", 
              "@id": "node589"
            }, 
            {
              "@about": "#node590", 
              "@id": "node590", 
              "@otu": "otu170", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node591", 
              "@id": "node591"
            }, 
            {
              "@about": "#node592", 
              "@id": "node592"
            }, 
            {
              "@about": "#node593", 
              "@id": "node593", 
              "@otu": "otu171", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node594", 
              "@id": "node594"
            }, 
            {
              "@about": "#node595", 
              "@id": "node595", 
              "@otu": "otu172", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node596", 
              "@id": "node596", 
              "@otu": "otu173", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node597", 
              "@id": "node597"
            }, 
            {
              "@about": "#node598", 
              "@id": "node598", 
              "@otu": "otu174", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node599", 
              "@id": "node599"
            }, 
            {
              "@about": "#node600", 
              "@id": "node600", 
              "@otu": "otu175", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node601", 
              "@id": "node601"
            }, 
            {
              "@about": "#node602", 
              "@id": "node602", 
              "@otu": "otu176", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node603", 
              "@id": "node603", 
              "@otu": "otu177", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node604", 
              "@id": "node604"
            }, 
            {
              "@about": "#node605", 
              "@id": "node605"
            }, 
            {
              "@about": "#node606", 
              "@id": "node606", 
              "@otu": "otu178", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node607", 
              "@id": "node607", 
              "@otu": "otu179", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node608", 
              "@id": "node608"
            }, 
            {
              "@about": "#node609", 
              "@id": "node609", 
              "@otu": "otu180", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node610", 
              "@id": "node610"
            }, 
            {
              "@about": "#node611", 
              "@id": "node611"
            }, 
            {
              "@about": "#node612", 
              "@id": "node612", 
              "@otu": "otu181", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node613", 
              "@id": "node613", 
              "@otu": "otu182", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node614", 
              "@id": "node614"
            }, 
            {
              "@about": "#node615", 
              "@id": "node615", 
              "@otu": "otu183", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node616", 
              "@id": "node616"
            }, 
            {
              "@about": "#node617", 
              "@id": "node617", 
              "@otu": "otu184", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node618", 
              "@id": "node618"
            }, 
            {
              "@about": "#node619", 
              "@id": "node619", 
              "@otu": "otu185", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node620", 
              "@id": "node620"
            }, 
            {
              "@about": "#node621", 
              "@id": "node621"
            }, 
            {
              "@about": "#node622", 
              "@id": "node622", 
              "@otu": "otu186", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node623", 
              "@id": "node623"
            }, 
            {
              "@about": "#node624", 
              "@id": "node624", 
              "@otu": "otu187", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node625", 
              "@id": "node625", 
              "@otu": "otu188", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node626", 
              "@id": "node626"
            }, 
            {
              "@about": "#node627", 
              "@id": "node627", 
              "@otu": "otu189", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node628", 
              "@id": "node628"
            }, 
            {
              "@about": "#node629", 
              "@id": "node629", 
              "@otu": "otu190", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }, 
            {
              "@about": "#node630", 
              "@id": "node630", 
              "@otu": "otu191", 
              "meta": [
                {
                  "$": true, 
                  "@datatype": "xsd:boolean", 
                  "@property": "ot:isLeaf", 
                  "@xsi:type": "nex:LiteralMeta"
                }
              ]
            }
          ]
        }
      ]
    }
  }
}
</pre>