//
//  ContentView.swift
//  sst inc ios challenge1
//
//  Created by Goh Choong Wee on 31/8/26.
//

import SwiftUI

struct ContentView: View {
    
    @State private var fun = true
    @State private var toggle = true
    @State private var isSwitchOn = true
    
    var body: some View {
        VStack {
            Text("clicker")
            
            Button("Just click") {
            }
            
            Text("heh")
            Toggle("toggle", isOn: $toggle)
                .fontWeight(.bold)
            Toggle("with", isOn: $isSwitchOn) // Updated to match new variable name
                .fontWeight(.bold)
            Toggle("fun", isOn: $fun)
            
            NavigationStack {
                Text("First Page")
                
                NavigationLink("Go to next page") {
                    VStack(spacing: 20) {
                        Text("Second Page")
                        Button("Click Me") {
                        }
                        .buttonStyle(.borderedProminent)
                    }
                }
            }
        } // This brace ends the body property
    }
}
#Preview {
    ContentView()
}
