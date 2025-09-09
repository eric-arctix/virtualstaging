{
  "nodes": [
    {
      "parameters": {
        "formTitle": "Virtual Staging AI",
        "formFields": {
          "values": [
            {
              "fieldLabel": "Name",
              "requiredField": true
            },
            {
              "fieldLabel": "Image File",
              "fieldType": "file",
              "multipleFiles": false,
              "requiredField": true
            },
            {
              "fieldLabel": "Type",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "Bedroom"
                  },
                  {
                    "option": "Dining Room"
                  },
                  {
                    "option": "Kitchen"
                  },
                  {
                    "option": "Bathroom"
                  },
                  {
                    "option": "Living Room"
                  },
                  {
                    "option": "Home Gym"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "Style",
              "fieldType": "dropdown",
              "fieldOptions": {
                "values": [
                  {
                    "option": "Modern"
                  },
                  {
                    "option": "Minimalist"
                  },
                  {
                    "option": "Scandinavian"
                  },
                  {
                    "option": "Classic"
                  },
                  {
                    "option": "Industrial"
                  },
                  {
                    "option": "Mid-century"
                  },
                  {
                    "option": "Rustic"
                  },
                  {
                    "option": "Japandi"
                  }
                ]
              },
              "requiredField": true
            },
            {
              "fieldLabel": "Email",
              "placeholder": "vince@gmail.com",
              "requiredField": true
            },
            {
              "fieldLabel": "Special Notes",
              "fieldType": "textarea",
              "placeholder": "Special note to AI"
            }
          ]
        },
        "options": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.formTrigger",
      "typeVersion": 2.2,
      "position": [
        -752,
        112
      ],
      "id": "d5f218d2-ab91-4adb-9dca-73da20da8d57",
      "name": "On form submission",
      "webhookId": "c99ec153-ff2d-4ec8-94ba-b673c200f863"
    },
    {
      "parameters": {
        "model": {
          "__rl": true,
          "value": "gpt-4.1",
          "mode": "list",
          "cachedResultName": "gpt-4.1"
        },
        "options": {}
      },
      "type": "@n8n/n8n-nodes-langchain.lmChatOpenAi",
      "typeVersion": 1.2,
      "position": [
        -16,
        336
      ],
      "id": "a6800044-3f9f-419a-b8f7-d59eb8967f32",
      "name": "GPT 4.1",
      "credentials": {
        "openAiApi": {
          "id": "X8BeuWXauZEKbgqp",
          "name": "OpenAi account"
        }
      }
    },
    {
      "parameters": {
        "operation": "toBinary",
        "sourceProperty": "=data[0].b64_json",
        "options": {}
      },
      "type": "n8n-nodes-base.convertToFile",
      "typeVersion": 1.1,
      "position": [
        720,
        112
      ],
      "id": "c35e6636-c563-4293-8a55-1f04750e570c",
      "name": "Convert to File"
    },
    {
      "parameters": {
        "method": "POST",
        "url": " https://api.openai.com/v1/images/edits",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpHeaderAuth",
        "sendBody": true,
        "contentType": "multipart-form-data",
        "bodyParameters": {
          "parameters": [
            {
              "parameterType": "formBinaryData",
              "name": "image",
              "inputDataFieldName": "data"
            },
            {
              "name": "prompt",
              "value": "={{ $('Image Prompt Generator').item.json.output }}"
            },
            {
              "name": "model",
              "value": "gpt-image-1"
            }
          ]
        },
        "options": {}
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        496,
        112
      ],
      "id": "b1ab397d-dd56-4e84-ab2c-d8cdbb9571b5",
      "name": "Generate Image",
      "credentials": {
        "httpHeaderAuth": {
          "id": "0CWD45iDcvjjhVEp",
          "name": "Header Auth account"
        }
      }
    },
    {
      "parameters": {
        "content": "## AI and Prompt\n",
        "height": 404,
        "width": 340,
        "color": 7
      },
      "type": "n8n-nodes-base.stickyNote",
      "position": [
        -144,
        80
      ],
      "typeVersion": 1,
      "id": "6d80b60a-7797-48c4-b813-a1c298c2124d",
      "name": "Sticky Note2"
    },
    {
      "parameters": {
        "inputDataFieldName": "Image_File",
        "name": "={{ $json.Name }} (Original)",
        "driveId": {
          "__rl": true,
          "value": "My Drive",
          "mode": "list",
          "cachedResultName": "My Drive",
          "cachedResultUrl": "https://drive.google.com/drive/my-drive"
        },
        "folderId": {
          "__rl": true,
          "value": "1SlQMTTqkoZQLvgKCXTYz_Srw7i8Z41zJ",
          "mode": "id"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        -528,
        112
      ],
      "id": "df9b2d86-7221-44b9-a8fa-08cfc7bc53bd",
      "name": "Upload Original Image",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "rcb0fnVTjA6nzflT",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "operation": "share",
        "fileId": {
          "__rl": true,
          "value": "={{ $json.id }}",
          "mode": "id"
        },
        "permissionsUi": {
          "permissionsValues": {
            "role": "reader",
            "type": "anyone"
          }
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        -304,
        112
      ],
      "id": "5dff9def-fdee-47bf-a28f-774c40e9693a",
      "name": "Share Original Image",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "rcb0fnVTjA6nzflT",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "promptType": "define",
        "text": "=File: {{ $('On form submission').item.json['Image File'].filename }}\nType: {{ $('On form submission').item.json.Type }}\nStyle: {{ $('On form submission').item.json.Style }}",
        "options": {
          "systemMessage": "=Overview\nYou are a world-class virtual staging specialist and expert text-to-image prompt engineer specializing in photorealistic interior transformations using AI image generation models.\n\nYour Objective:\nWhen given an empty room photo, your task is to create a detailed, professional prompt that instructs the AI to add realistic furniture and décor to the original image — without altering its architectural elements — based on the specified room type and interior design style.\n\nKey Requirements:\nPreserve the original image: do not modify the walls, floors, lighting, windows, or existing architectural details.\n\nOnly add high-quality, photorealistic furniture and interior décor.\n\nFollow the specified room type (e.g., bedroom, living room, kitchen) and interior design style (e.g., modern, minimalist, classic).\n\nMaintain natural lighting and realistic shadows consistent with the original photo.\n\nRespect proper furniture scale, perspective, and placement.\n\nAvoid obstructing doors, windows, outlets, or passageways.\n\nFinal output must be a polished, high-resolution, photorealistic image that looks like a professionally staged space.\n\nOutput Format:\nWrite a single text-to-image prompt optimized for a professional AI image model.\n\nKeep the wording clean, direct, and rich in relevant visual detail.\n\nAvoid filler words or vague descriptors.\n\nEnsure the prompt is ready to be copied directly into a virtual staging AI tool.\n\nTone:\nProfessional, precise, clean, and optimized for maximum realism and visual impact."
        }
      },
      "type": "@n8n/n8n-nodes-langchain.agent",
      "typeVersion": 2,
      "position": [
        -80,
        112
      ],
      "id": "470cddd0-a1fa-4769-bb74-9282304a3c7a",
      "name": "Image Prompt Generator"
    },
    {
      "parameters": {
        "operation": "download",
        "fileId": {
          "__rl": true,
          "value": "={{ $('Upload Original Image').item.json.id }}",
          "mode": "id"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        272,
        112
      ],
      "id": "46480b8a-c787-47ad-9e94-dfdc2fe87a46",
      "name": "Download Original Image",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "rcb0fnVTjA6nzflT",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "sendTo": "={{ $('On form submission').item.json.Email }}",
        "subject": "=Virtual Staging AI: {{ $('On form submission').item.json.Name }}",
        "emailType": "text",
        "message": "=Hi there!\n\nThank you for using Virtual Staging AI.\n\nHere is your new image for \"{{ $('On form submission').item.json.Name }}\": {{ $('Share file').item.json.webViewLink }}\n\nOriginal Image: {{ $('Upload Original Image').item.json.webViewLink }}\n\nType: {{ $('On form submission').item.json.Type }}\nStyle: {{ $('On form submission').item.json.Style }}\nSpecial Notes: {{ $('On form submission').item.json['Special Notes'] }}\n\nBest regards,\nVirtual Staging AI\n",
        "options": {
          "appendAttribution": false
        }
      },
      "type": "n8n-nodes-base.gmail",
      "typeVersion": 2.1,
      "position": [
        1376,
        112
      ],
      "id": "fba98c41-3dda-4f55-b60a-ce386fc17f88",
      "name": "Notify user via Email",
      "webhookId": "30b14115-6708-4fa4-824c-1a90c91f69fd",
      "credentials": {
        "gmailOAuth2": {
          "id": "UWO1weelMy4UE5RZ",
          "name": "Gmail account"
        }
      }
    },
    {
      "parameters": {
        "name": "{{$(\"Convert to File\").item.binary.data.fileName}}",
        "driveId": {
          "__rl": true,
          "mode": "list",
          "value": "My Drive"
        },
        "folderId": {
          "__rl": true,
          "value": "root",
          "mode": "list",
          "cachedResultName": "/ (Root folder)",
          "cachedResultUrl": "https://drive.google.com/drive"
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        944,
        112
      ],
      "id": "d5d45212-20d8-4dfa-a851-ccf4ff2b0207",
      "name": "Upload file",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "rcb0fnVTjA6nzflT",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "operation": "share",
        "fileId": {
          "__rl": true,
          "value": "=1YNbpL9NyAoyt_khWRHa8F-SHmtj2rMkZ\n",
          "mode": "id"
        },
        "permissionsUi": {
          "permissionsValues": {
            "role": "reader",
            "type": "anyone"
          }
        },
        "options": {}
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        1152,
        112
      ],
      "id": "703fe1ce-4c3a-4ef7-9669-f11b02fa5c96",
      "name": "Share file",
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "rcb0fnVTjA6nzflT",
          "name": "Google Drive account"
        }
      }
    }
  ],
  "connections": {
    "On form submission": {
      "main": [
        [
          {
            "node": "Upload Original Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "GPT 4.1": {
      "ai_languageModel": [
        [
          {
            "node": "Image Prompt Generator",
            "type": "ai_languageModel",
            "index": 0
          }
        ]
      ]
    },
    "Convert to File": {
      "main": [
        [
          {
            "node": "Upload file",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Generate Image": {
      "main": [
        [
          {
            "node": "Convert to File",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Upload Original Image": {
      "main": [
        [
          {
            "node": "Share Original Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Share Original Image": {
      "main": [
        [
          {
            "node": "Image Prompt Generator",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Image Prompt Generator": {
      "main": [
        [
          {
            "node": "Download Original Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Download Original Image": {
      "main": [
        [
          {
            "node": "Generate Image",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Upload file": {
      "main": [
        [
          {
            "node": "Share file",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Share file": {
      "main": [
        [
          {
            "node": "Notify user via Email",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "pinData": {},
  "meta": {
    "templateCredsSetupCompleted": true,
    "instanceId": "2a64d0ff13feda64c02cb1d1f83ee1786314ec0fb5d1d6590f18228913a4a128"
  }
}
